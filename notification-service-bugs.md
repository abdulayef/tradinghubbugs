# Notification Service — Bug Report & Fix Guide

**Project:** TradeHub OrderBook  
**Date:** February 26, 2026  
**Analyzed by:** GitHub Copilot  
**Issue:** Real-time notifications are not appearing in the UI

---

## Table of Contents

1. [Overview](#overview)
2. [Bug 1 — Interceptor Registered Twice](#bug-1--interceptor-registered-twice)
3. [Bug 2 — WebSocket Bypasses API Gateway (Root Cause)](#bug-2--websocket-bypasses-api-gateway-root-cause)
4. [Bug 3 — Auth Call Crashes WebSocket Handshake Silently](#bug-3--auth-call-crashes-websocket-handshake-silently)
5. [Bug 4 — No Toast Shown for Real-Time Notifications](#bug-4--no-toast-shown-for-real-time-notifications)
6. [Summary Table](#summary-table)

---

## Overview

When a user performs an action (e.g., places or cancels an order), the notification service:
1. Receives a Kafka event from the order/trade service
2. Saves the notification to the database
3. Pushes it in real-time via WebSocket (STOMP) to the correct user in the UI

The problem is that real-time push is failing — the UI never receives the WebSocket message.  
After analyzing all relevant files, **4 bugs** were found. The most critical ones prevent the STOMP session from ever being established.

---

## Bug 1 — Interceptor Registered Twice

### Severity: 🔴 High

### What is the problem?

There are **two separate Java classes** that both register the same `WsJwtChannelInterceptor`:

**File 1:** `notification-service/src/main/java/com/ab/notificationservice/websocket/WsConfig.java`

```java
@Override
public void configureClientInboundChannel(ChannelRegistration registration) {
    registration.interceptors(jwtChannelInterceptor); // ← registers interceptor here
}
```

**File 2:** `notification-service/src/main/java/com/ab/notificationservice/websocket/WsInboundConfig.java`

```java
@Override
public void configureClientInboundChannel(ChannelRegistration registration) {
    registration.interceptors(interceptor); // ← registers the SAME interceptor again
}
```

Spring calls **all** classes that implement `WebSocketMessageBrokerConfigurer`, so the interceptor runs **twice** on every incoming STOMP frame. This means the JWT is validated twice per message, doubling unnecessary processing and potentially causing unexpected behavior.

### How to Fix

**Delete** the file `WsInboundConfig.java` entirely — it is redundant.  
`WsConfig.java` already handles everything correctly.

**File to delete:**
```
notification-service/src/main/java/com/ab/notificationservice/websocket/WsInboundConfig.java
```

You can delete it in VS Code by right-clicking the file in the Explorer panel and selecting **Delete**.

---

## Bug 2 — WebSocket Bypasses API Gateway (Root Cause)

### Severity: 🔴 High — Most Likely Root Cause

### What is the problem?

In the UI, the WebSocket connects **directly** to the notification service on port `8090`, bypassing the API Gateway entirely:

**File:** `ui/src/ws/notificationsSocket.js` — Line 5

```js
// WRONG — connects directly to notification-service, bypassing API Gateway
const WS_URL = "http://localhost:8090/ws";
```

However, all other API calls in the UI go through the **API Gateway on port `8080`**. The API Gateway already has a proper route configured for WebSocket connections:

**File:** `api-gateway/src/main/java/com/ab/apigateway/config/RoutesConfig.java`

```java
.route("notifications-ws", r -> r.path("/ws/**")
    .uri("lb://NOTIFICATION-SERVICE"))  // ← gateway already routes /ws/** correctly
```

Connecting directly to port `8090` can fail because:
- In Docker/production environments, port `8090` may not be exposed externally
- CORS rules on the notification service only allow `http://localhost:3000`, but the gateway CORS config may differ
- It creates an inconsistency — all other calls go through `8080` but WebSocket goes to `8090`

### How to Fix

Change the `WS_URL` in `notificationsSocket.js` to go through the API Gateway:

**File:** `ui/src/ws/notificationsSocket.js`

```js
// BEFORE (wrong)
const WS_URL = "http://localhost:8090/ws";

// AFTER (correct — goes through API Gateway like all other API calls)
const WS_URL = "http://localhost:8080/ws";
```

That is the **only change needed** in this file — just change `8090` to `8080`.

---

## Bug 3 — Auth Call Crashes WebSocket Handshake Silently

### Severity: 🔴 High

### What is the problem?

When a WebSocket client sends a STOMP `CONNECT` frame, the `WsJwtChannelInterceptor` validates the JWT token. As part of this, it calls `UserIdResolver.resolveUserId()` which makes an **HTTP call to the auth service** to look up the user's ID by username.

**File:** `notification-service/src/main/java/com/ab/notificationservice/security/UserIdResolver.java`

```java
public Long resolveUserId(String username, String bearerToken) {
    return cache.computeIfAbsent(username, u ->
            webClientBuilder.build()
                    .get()
                    .uri(authBaseUrl + "/api/v1/users/by-username/{username}", u)
                    .header("Authorization", "Bearer " + bearerToken)
                    .retrieve()
                    .bodyToMono(UserDto.class)
                    .map(UserDto::id)
                    .block()  // ← NO error handling here!
    );
}
```

The `.block()` call has **no error handling**. If the auth service is:
- Temporarily down or slow
- Returns a 4xx or 5xx error
- Times out

...it throws an exception inside `WsJwtChannelInterceptor.preSend()`. This **silently kills the STOMP CONNECT** — the client session is rejected, the user is never registered in Spring's `SimpUserRegistry`, and any subsequent `convertAndSendToUser(...)` calls find no active session for that user, so notifications are never delivered.

You can confirm this is happening by checking server logs for lines like:

```
WS USERS CONNECTED=[]
WS USER '5' sessions=NONE
```

### How to Fix

Add a `try/catch` with a proper fallback in `UserIdResolver.java`, and add a timeout to prevent the handshake from hanging:

**File:** `notification-service/src/main/java/com/ab/notificationservice/security/UserIdResolver.java`

```java
import java.time.Duration;

public Long resolveUserId(String username, String bearerToken) {
    return cache.computeIfAbsent(username, u -> {
        try {
            return webClientBuilder.build()
                    .get()
                    .uri(authBaseUrl + "/api/v1/users/by-username/{username}", u)
                    .header("Authorization", "Bearer " + bearerToken)
                    .retrieve()
                    .bodyToMono(UserDto.class)
                    .map(UserDto::id)
                    .timeout(Duration.ofSeconds(3))  // ← add timeout
                    .block();
        } catch (Exception ex) {
            log.error("Failed to resolve userId for username={}: {}", username, ex.getMessage());
            throw new IllegalStateException("Cannot resolve userId for WebSocket auth: " + username, ex);
        }
    });
}
```

Also add proper error handling in `WsJwtChannelInterceptor.preSend()` so a failed auth returns a clean rejection:

**File:** `notification-service/src/main/java/com/ab/notificationservice/websocket/WsJwtChannelInterceptor.java`

```java
@Override
public Message<?> preSend(Message<?> message, MessageChannel channel) {
    StompHeaderAccessor accessor = StompHeaderAccessor.wrap(message);

    if (StompCommand.CONNECT.equals(accessor.getCommand())) {
        try {
            String authHeader = accessor.getFirstNativeHeader("Authorization");
            if (authHeader == null) authHeader = accessor.getFirstNativeHeader("authorization");
            String token = jwtService.extractToken(authHeader);

            if (token == null || token.isBlank()) {
                throw new IllegalArgumentException("Missing Authorization header");
            }

            String username = jwtService.extractUsername(token);
            Long userId = userIdResolver.resolveUserId(username, token);

            Principal principal = new UsernamePasswordAuthenticationToken(
                    userId.toString(), null, List.of()
            );
            accessor.setUser(principal);
            log.info("WS CONNECT username={} userId={}", username, userId);

        } catch (Exception ex) {
            log.error("WS CONNECT rejected: {}", ex.getMessage());
            throw new org.springframework.messaging.MessageDeliveryException(
                    message, "WebSocket auth failed: " + ex.getMessage(), ex
            );
        }
    }
    return message;
}
```

---

## Bug 4 — No Toast Shown for Real-Time Notifications

### Severity: 🟡 Medium

### What is the problem?

When a real-time WebSocket notification arrives, it dispatches a custom browser event:

**File:** `ui/src/App.js`

```js
const handleNotification = useCallback((dto) => {
    window.dispatchEvent(new CustomEvent("notif:ws", { detail: dto }));
}, []);
```

In `NotificationContainer.jsx`, the event listener catches this and **adds it to the dropdown list** — but it **never shows a toast or any visible alert**. The user gets no signal that something new arrived unless they actively click the bell icon.

**File:** `ui/src/components/NotificationContainer/NotificationContainer.jsx`

```js
const handler = (e) => {
    const dto = e.detail;
    const n = normalizeDto(dto);

    setNotifications((prev) => {
        if (prev.some((x) => x.id === n.id)) return prev;
        return [n, ...prev].slice(0, 50);
    });

    setUnreadCount((c) => (typeof c === "number" ? c + 1 : c));
    // ← No toast here! User sees nothing unless they open the bell dropdown
};
```

### How to Fix

Add a `toast()` call inside the handler. The project already has `react-hot-toast` imported in the file:

**File:** `ui/src/components/NotificationContainer/NotificationContainer.jsx`

```js
// react-hot-toast is already imported at the top of this file
import toast from "react-hot-toast";

// Inside the useEffect handler, add a toast call:
const handler = (e) => {
    const dto = e.detail;
    const n = normalizeDto(dto);

    setNotifications((prev) => {
        if (prev.some((x) => x.id === n.id)) return prev;
        return [n, ...prev].slice(0, 50);
    });

    setUnreadCount((c) => (typeof c === "number" ? c + 1 : c));

    // ADD THIS — show a toast so the user sees a live alert
    toast(n.title || "New notification", {
        icon: "🔔",
        duration: 4000,
    });
};
```

---

## Summary Table

| # | Severity | File | Problem | Fix |
|---|----------|------|---------|-----|
| 1 | 🔴 High | `websocket/WsInboundConfig.java` | `WsJwtChannelInterceptor` is registered twice | Delete `WsInboundConfig.java` |
| 2 | 🔴 High | `ui/src/ws/notificationsSocket.js` | WS connects to `:8090` directly, bypassing API Gateway | Change `8090` → `8080` |
| 3 | 🔴 High | `security/UserIdResolver.java` | No error handling on `.block()` — auth failure silently kills WS session | Add try/catch + `.timeout()` |
| 4 | 🟡 Medium | `NotificationContainer.jsx` | No toast shown when notification arrives | Add `toast(n.title)` in the event handler |

---

## Recommended Fix Order

1. **Fix Bug 2 first** — change `8090` to `8080` in `notificationsSocket.js`. This is a one-line change and is the most likely root cause.
2. **Fix Bug 3** — add error handling to `UserIdResolver.java` so a failing auth service does not silently break the WebSocket handshake.
3. **Fix Bug 1** — delete `WsInboundConfig.java` to remove the duplicate interceptor registration.
4. **Fix Bug 4** — add the toast call in `NotificationContainer.jsx` for a better user experience.

After applying fix #2 and #3, restart the notification service and the UI — real-time notifications should start appearing.
