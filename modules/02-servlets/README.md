---
title: "Unit 2: Servlets"
workshop: "Advanced Java Workshop"
unit: 2
faculty: "Prof. Tushar Mahore"
source_syllabus: "MIT ADT University, School of Engineering and Sciences (SOES)"
---

# Module 2: Servlets

> Self-paced module 2 of 2  |  Advanced Java: Self-Paced Track
> Prepared by Prof. Tushar Mahore

**When you finish this module:** work through [`assignments/02-servlets.md`](../../assignments/02-servlets.md) (10 questions, easy to moderate). That completes this self-paced track.

---

## 1. Introduction and Learning Objectives

In Unit 1 you learned what HTTP (HyperText Transfer Protocol) is, how a browser and a server talk to each other using requests and responses, and what a web container (also called an application server) does. It is the program that sits on the server, listens for incoming HTTP requests, and hands them off to your Java code. But we never actually wrote that "Java code" that receives a request. That is exactly what this unit is about.

Think about what happens every time you open the IRCTC (Indian Railway Catering and Tourism Corporation) website to book a train ticket, or open the Swiggy app to order food. You type in a source and destination, or you pick a restaurant, and you click a button. Somewhere, on some server, far away from your phone, a piece of code wakes up, reads what you sent, talks to a database, decides what to reply, and sends back a web page or a JSON (JavaScript Object Notation) response. That piece of server-side code is very often a **servlet**, or something built on the same foundation that a servlet established.

A servlet is nothing but a Java class that knows how to receive an HTTP request and produce an HTTP response. It is the most fundamental building block of "server-side Java": every later technology you will meet in this workshop (JSP, that is, JavaServer Pages, Spring MVC controllers, REST APIs written in Java) is, underneath, still built on the same servlet model you are about to learn. If you understand servlets deeply, everything after this unit becomes much easier, because you are really just learning more convenient ways of writing the same underlying thing.

This unit will walk you from "what problem does a servlet even solve" all the way to session management and cookies, the mechanisms that let a website "remember" who you are as you click from page to page, the same way your college ERP portal remembers you are logged in even though you have navigated to five different pages.

### Learning Objectives

By the end of this unit, you should be able to:

1. Explain what a servlet is, why servlets were introduced, and where a servlet sits inside a running web application.
2. Describe the servlet life cycle (`init()`, `service()`, `doGet()`, `doPost()`, `destroy()`) and explain why a servlet is created only once but handles many requests, and what danger this creates.
3. Write a complete servlet that handles both GET and POST HTTP requests, and configure it either through `web.xml` (the deployment descriptor) or through the `@WebServlet` annotation.
4. Use `ServletContext` and `ServletConfig` correctly to read initialization parameters at the application level and at the individual-servlet level.
5. Use request, session, and context attributes to pass data between different parts of a web application, and use `RequestDispatcher` to forward or include another resource.
6. Design and implement a `Filter` that intercepts requests and responses for cross-cutting concerns such as logging or authentication.
7. Use `Cookie` and `HttpSession` to maintain state across multiple HTTP requests, and explain why this is necessary given that HTTP itself is stateless.
8. Compare the four session tracking techniques (cookies, hidden form fields, URL rewriting, SSL sessions) and configure session timeout appropriately.

---

## 2. The Servlet API and the Servlet Model

### 2.1 The Problem: Life Before Servlets

Before we learn what a servlet is, let's understand why it was invented. Every technology exists to solve a real, painful problem; servlets are no exception.

> [!example] Analogy: A Restaurant That Hires a New Chef for Every Single Customer
> Imagine a restaurant where, the moment a customer walks in and places an order, the restaurant does not have a chef standing by. Instead, it runs outside, finds a random person on the street, quickly trains them to cook exactly one dish, has them cook it, serves the customer, and then fires that person. The next customer who walks in? The whole hiring, training, cooking, and firing cycle happens all over again, from scratch.
>
> That sounds insane for a restaurant, and it was almost exactly how the earliest server-side web technology, called CGI (Common Gateway Interface), worked.

In the early days of the web (early to mid 1990s), when a browser asked a server to run some dynamic logic (for example, "search this database and show me results"), the server would start a **brand new operating system process** for every single incoming request. That process would run a program (commonly written in Perl or C), do its job, print the HTML output, and then the process would be destroyed. For the very next request, even from the very same user, one second later, the server would start an entirely new process again.

This had two big problems:

1. **It was extremely slow and heavy.** Starting an operating system process is expensive: the operating system has to allocate memory, set up the process, load the program, and so on. Doing this for every single HTTP request, when a busy website might get thousands of requests per second, simply does not scale.
2. **It did not reuse anything.** Every process started with a "cold" state: no shared memory, no ability to easily keep a database connection open and reuse it, no shared cache. Every request paid the full cost of starting fresh.

Sun Microsystems (the original creator of Java) looked at this problem and proposed a different model in 1997: instead of starting a new process for every request, what if the server started the "chef" (your Java code) only **once**, kept it alive in memory, and simply called a method on it every time a new order (an HTTP request) came in? That Java class is a **servlet**, and the "restaurant" that manages its entire life is the **web container** (also called a **servlet container** or **application server**, for example, Apache Tomcat).

### 2.2 What Exactly Is a Servlet?

A **servlet** is a Java class that implements the `javax.servlet.Servlet` interface (usually indirectly, by extending a convenience class called `HttpServlet`), whose job is to receive an HTTP request, process it (read parameters, talk to a database, run business logic), and produce an HTTP response (usually HTML, but it could be JSON, an image, a PDF: anything).

The key idea that makes servlets efficient is this: **the web container creates one single instance of your servlet class and reuses that same instance for every request that comes in**, handling multiple requests concurrently using multiple threads. This is the single most important architectural fact about servlets, and we will come back to it strongly in Section 3 because it has a serious consequence for how you are allowed to write your code.

### 2.3 Where Does a Servlet Fit in a Web Application?

Picture the full journey of a request:

```txt
Browser (Client)
     |
     |  1. Sends HTTP request, e.g. GET /myapp/hello
     v
Web Container / Application Server (e.g. Apache Tomcat)
     |
     |  2. Container looks at the URL, decides which servlet
     |     should handle it (based on web.xml or @WebServlet)
     v
Your Servlet (a Java object living inside the container)
     |
     |  3. Servlet reads the request, maybe talks to a database,
     |     builds an HTML/JSON response
     v
Web Container
     |
     |  4. Sends the HTTP response back
     v
Browser (Client): renders the page
```

The web container is doing a huge amount of work on your behalf that you never have to write yourself: it listens on a network port (e.g. port 8080), understands the raw bytes of HTTP, parses them into convenient Java objects (`HttpServletRequest` and `HttpServletResponse`), manages a thread pool so multiple requests can be served at once, manages the life cycle of your servlet objects, and much more. As an application developer, you get to focus purely on your servlet's logic. This division of labour, the container handles the "plumbing," you handle the "business logic," is called **Inversion of Control**, and it is a theme you will see again and again in later, more advanced Java frameworks like Spring.

> [!note] Where servlets live in the folder structure
> A deployed web application (packaged as a `.war` file, Web Application Archive) has a `WEB-INF` folder. Inside it sits `web.xml` (the deployment descriptor) and a `classes` folder containing your compiled servlet `.class` files, plus a `lib` folder for any external `.jar` dependencies. The container reads this structure to know what servlets exist and how to route requests to them.

---

## 3. The Servlet Life Cycle

### 3.1 Analogy: A Restaurant Kitchen That Fires Up Once

> [!example] Analogy: One Kitchen, Many Orders
> Think of a real, well-run restaurant kitchen, not the chaotic one from Section 2.1. In the morning, the head chef arrives, sets up the kitchen: sharpens knives, preheats the tandoor, checks the day's stock of vegetables. This setup happens exactly **once** per day, no matter how many customers eventually walk in.
>
> Then, through the whole day, the same kitchen (with the same chef, same equipment, same pre-heated tandoor) handles order after order after order, hundreds of them, without shutting down and restarting in between. Each order is handled quickly precisely because the expensive setup work was already done once, at the start of the day.
>
> At the end of the day, when the restaurant closes, the chef does a proper shutdown: turns off the tandoor, puts away the ingredients, cleans the kitchen. This shutdown also happens exactly **once**.
>
> This "setup once, handle many orders, shutdown once" pattern is *exactly* the servlet life cycle.

### 3.2 The Three Life Cycle Phases

The web container manages every servlet through three phases, using three corresponding methods that are declared in the `Servlet` interface:

| Phase | Method | Called | Analogy |
|---|---|---|---|
| Initialization | `init()` | Exactly **once**, when the servlet is loaded (usually on the first request to it, or at container startup if configured) | Chef arrives, preheats the kitchen |
| Request handling | `service()` | **Once per incoming request**, and it can run concurrently on different threads for different simultaneous requests | Chef cooks one order |
| Destruction | `destroy()` | Exactly **once**, when the container is shutting down or unloading the servlet | Chef shuts the kitchen down for the day |

When you extend `HttpServlet` (which almost everyone does; you rarely implement the raw `Servlet` interface directly), the `service()` method is already implemented for you. It looks at the HTTP method of the incoming request (GET, POST, PUT, DELETE, etc.) and automatically calls the matching method on your class: `doGet()` for a GET request, `doPost()` for a POST request, `doPut()` for PUT, `doDelete()` for DELETE, and so on. You almost never override `service()` yourself; you override `doGet()`/`doPost()`/etc. instead, and let `HttpServlet`'s built-in `service()` do the routing for you.

![The servlet life cycle: init once, service many times, destroy once](diagrams/servlet_lifecycle.png)

So the real method call sequence, from the container's point of view, is:

```txt
1. Container starts the app / receives the first request for this servlet
2. Container creates ONE instance of your servlet class (calls the constructor)
3. Container calls init(ServletConfig config)         --> runs ONCE
4. For EVERY incoming request:
       Container calls service(request, response)
           --> HttpServlet's service() checks the HTTP method
           --> calls doGet() or doPost() or doPut() ... accordingly
5. When the app is undeployed / server shuts down:
   Container calls destroy()                          --> runs ONCE
```

> [!warning] Thread Safety: The Single Most Important Rule in This Unit
> Because the container creates **only one instance** of your servlet and reuses it for **every** request, and because many requests can arrive at the exact same time from different users, your `service()`, `doGet()`, and `doPost()` methods can run **concurrently, on multiple threads, against the same servlet object**.
>
> This means: **never store per-request or per-user data in an instance variable (a field) of your servlet class.** If User A's request sets `this.username = "tushar"` and, a millisecond later, User B's request on a different thread sets `this.username = "priya"`, then when User A's thread finally reads `this.username` back, it might read `"priya"` instead, because both requests are sharing the *same* servlet object and therefore the *same* fields. This is called a **race condition**, and it is one of the most common and dangerous mistakes beginners make with servlets.
>
> The fix is simple: only use **local variables** (declared inside `doGet()`/`doPost()`) for anything that is specific to one request. Local variables live on the thread's own stack, so each thread automatically gets its own private copy. Reserve instance variables only for things that are genuinely meant to be shared and constant across all users, such as a read-only configuration value loaded once in `init()`.

### 3.3 Complete Example: Life Cycle Demonstration Servlet

Below is a complete, realistic servlet whose entire purpose is to make the life cycle visible by printing a message at each stage. In real projects you would not print like this everywhere, but it is the clearest way to *see* the life cycle happen.

```java
package com.foodexpress.unit2;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletConfig;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class LifeCycleDemoServlet extends HttpServlet {

    // Safe to use as an instance variable ONLY because it is set once
    // in init() and never changed afterwards (read-only for all requests).
    private String kitchenName;

    // A counter to show requests being handled. NOTE: incrementing a
    // shared instance variable like this is NOT thread-safe in real
    // production code (see the warning above); we use it here only
    // to demonstrate that the SAME servlet object serves every request.
    private int requestCount = 0;

    @Override
    public void init(ServletConfig config) throws ServletException {
        super.init(config);
        this.kitchenName = "Tandoor Kitchen #1";
        System.out.println("[INIT] " + kitchenName + " is being set up. This prints only ONCE.");
    }

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        requestCount++;

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        out.println("<html><body>");
        out.println("<h2>Welcome to " + kitchenName + "</h2>");
        out.println("<p>This servlet object has now handled " + requestCount + " request(s).</p>");
        out.println("<p>Notice the servlet object itself was never re-created between requests.</p>");
        out.println("</body></html>");
    }

    @Override
    public void destroy() {
        System.out.println("[DESTROY] " + kitchenName + " is shutting down. This prints only ONCE.");
    }
}
```

#### Line-by-line explanation

- `package com.foodexpress.unit2;`: every Java class belongs to a package; this simply groups our servlet classes under a sensible namespace, exactly as you would do for any Core Java class.
- `import javax.servlet.*` / `import javax.servlet.http.*`: we import the Servlet API classes. Note we use `javax.servlet.*`, not `jakarta.servlet.*`: this workshop targets the classic Java EE (pre-rename) Servlet API, which is what you will find bundled with tools like Apache Tomcat 9 and earlier.
- `public class LifeCycleDemoServlet extends HttpServlet`: we extend `HttpServlet`, the standard convenience base class. It already implements the raw `Servlet` interface and provides the HTTP-method-aware `service()` method described above, so we only need to override the pieces we care about.
- `private String kitchenName;`: an instance variable. As the comment explains, this is safe here because it is written exactly once (in `init()`) and never modified again; every thread reading it afterwards reads the same, unchanging value.
- `private int requestCount = 0;`: deliberately included to *demonstrate* that the same object survives across requests (the count keeps increasing). The comment is important: in a real multi-user production system, incrementing a shared counter like this without synchronization is a classic race condition; we accept that here purely for teaching clarity.
- `public void init(ServletConfig config) throws ServletException`: overrides the life cycle method the container calls exactly once, before the servlet handles its first request. We call `super.init(config)` first: this is required so that `HttpServlet`'s internal bookkeeping (like storing the `ServletConfig` object so `getServletConfig()` works later) still happens.
- `this.kitchenName = "Tandoor Kitchen #1";`: our one-time setup work, the equivalent of the chef preheating the tandoor.
- `System.out.println(...)`: printed to the server's console/log so you, the developer, can literally watch the container call `init()` only once, no matter how many browser requests you fire afterwards.
- `protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException`: this is the method that actually runs for every GET request. `HttpServletRequest` represents the incoming request (headers, parameters, etc.); `HttpServletResponse` is what we use to build the reply.
- `requestCount++;`: increments our (unsafe, for-demo-only) shared counter.
- `response.setContentType("text/html");`: tells the browser what kind of content is coming in the response body, so it knows to render it as an HTML page rather than, say, downloading it as a plain text file.
- `PrintWriter out = response.getWriter();`: gets a writer object connected to the response's output stream; anything we `println` here becomes part of the HTTP response body sent back to the browser.
- The `out.println(...)` lines build a small HTML page by hand. This is the most primitive way to generate HTML from a servlet (later, JSP will give you a much nicer way), but it is important to see it done manually at least once so you understand what is really happening underneath.
- `public void destroy()`: overrides the life cycle method the container calls exactly once, when the servlet is being taken out of service (e.g., the app is undeployed, or the server is shutting down). This is where you would release resources you opened in `init()`, closing a shared database connection pool, stopping a background thread, and so on.

> [!tip] How to prove this to yourself
> Deploy this servlet, hit its URL five times in a row from your browser. Watch the server console: `[INIT]` prints exactly once, at the very first hit. The `requestCount` value in the page keeps increasing (1, 2, 3, 4, 5), proof that it is the *same* servlet object answering every single request, not a fresh one each time.

---

## 4. HTTP Methods, `HttpServletRequest`/`HttpServletResponse`, and the Deployment Descriptor

### 4.1 HTTP Methods in the Context of Servlets

Recall from Unit 1 that HTTP defines several "verbs" (methods) that describe the *intent* of a request. `HttpServlet` gives you one method per verb, and the container's built-in `service()` routes automatically to the right one:

| HTTP Method | Servlet Method | Typical Intent | Real-World Example |
|---|---|---|---|
| GET | `doGet()` | Retrieve/read data; should not change anything on the server | Opening a product page on Amazon; the search results page after typing on Swiggy |
| POST | `doPost()` | Submit new data; often changes server state (creates something) | Submitting a college admission form; placing an order on Swiggy |
| PUT | `doPut()` | Replace/update an existing resource entirely | Updating your full profile details in one go via an API |
| DELETE | `doDelete()` | Remove a resource | Deleting a saved address from your Swiggy account |
| HEAD | `doHead()` | Same as GET but only headers, no body; used to check if a resource exists/changed | A tool checking if a file was updated, without downloading it |
| OPTIONS | `doOptions()` | Ask the server what methods/operations are supported | Browsers use this automatically before certain cross-origin requests |

![Incoming HTTP method routed to the matching servlet method](diagrams/servlet_method_mapping.png)

> [!note] GET vs POST: the practical difference beginners must remember
> GET sends its data as part of the URL itself (e.g., `?rollNo=101&name=Tushar`), which means the data is visible in the browser's address bar, gets stored in browser history, and has a length limit. GET is meant to be **safe and idempotent**: calling it many times should have the same effect as calling it once (like refreshing a search results page). POST sends its data inside the request body, hidden from the URL, has no meaningful size limit, and is the correct choice whenever the request changes something on the server, like submitting the IRCTC ticket booking form. **Never use GET for a login form**: the password would appear in plain text in the browser's history and in server access logs.

### 4.2 `HttpServletRequest` and `HttpServletResponse`

These two interfaces are the heart of every servlet method you write.

- `HttpServletRequest` represents everything about the incoming request: query/form parameters (`getParameter("name")`), headers (`getHeader("User-Agent")`), the requested URL, cookies, and (as you'll see in Section 6) attributes.
- `HttpServletResponse` represents everything about the outgoing reply: you use it to set the content type, write the response body (via `getWriter()` for text or `getOutputStream()` for binary data), set HTTP status codes (`response.setStatus(404)`), add headers, and add cookies.

### 4.3 The Deployment Descriptor: `web.xml`

Before Java 5 introduced annotations, the *only* way to tell the container "this URL should be handled by this servlet class" was an XML (eXtensible Markup Language) configuration file called `web.xml`, sitting at `WEB-INF/web.xml` inside your web application. This file is called the **deployment descriptor** because it describes how your application should be deployed and wired up.

Here is a complete, realistic `web.xml` that registers our `LifeCycleDemoServlet` from Section 3, plus a second servlet, and gives one of them an initialization parameter (which we will read in Section 5):

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
             http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
         version="4.0">

    <display-name>Advanced Java Workshop - Unit 2 Demo App</display-name>

    <!-- Application-wide (context) initialization parameter -->
    <context-param>
        <param-name>collegeName</param-name>
        <param-value>MIT ADT University, SOES</param-value>
    </context-param>

    <!-- Step 1: Declare the servlet and give it a logical name -->
    <servlet>
        <servlet-name>lifeCycleDemo</servlet-name>
        <servlet-class>com.foodexpress.unit2.LifeCycleDemoServlet</servlet-class>
    </servlet>

    <!-- Step 2: Map the logical name to a URL pattern -->
    <servlet-mapping>
        <servlet-name>lifeCycleDemo</servlet-name>
        <url-pattern>/lifecycle</url-pattern>
    </servlet-mapping>

    <!-- A second servlet, with its OWN init parameter -->
    <servlet>
        <servlet-name>greetingServlet</servlet-name>
        <servlet-class>com.foodexpress.unit2.GreetingServlet</servlet-class>
        <init-param>
            <param-name>defaultLanguage</param-name>
            <param-value>English</param-value>
        </init-param>
        <!-- Load this servlet at container startup, not on first request -->
        <load-on-startup>1</load-on-startup>
    </servlet>

    <servlet-mapping>
        <servlet-name>greetingServlet</servlet-name>
        <url-pattern>/greet</url-pattern>
    </servlet-mapping>

    <!-- Session timeout in MINUTES, applies to the whole application -->
    <session-config>
        <session-timeout>30</session-timeout>
    </session-config>

</web-app>
```

#### Line-by-line explanation

- `<?xml version="1.0" encoding="UTF-8"?>`: the standard XML declaration; every XML file starts this way.
- `<web-app ... version="4.0">`: the root element. The `xmlns`/`xsi:schemaLocation` attributes point to the official schema definition for Servlet API version 4.0 so tools (and the container) can validate the file's structure. `version="4.0"` tells the container which Servlet specification version this file follows.
- `<display-name>`: a human-friendly name for the application, shown in some admin consoles. Purely cosmetic.
- `<context-param>`: defines a key/value pair available to the **entire application** (every servlet can read it via `ServletContext`, covered in Section 5). Here, `collegeName` is set once for the whole app.
- `<servlet>` ... `<servlet-class>`: this block **declares** a servlet: `servlet-name` is a short, internal nickname you choose; `servlet-class` is the fully qualified Java class name the container should instantiate.
- `<servlet-mapping>`: this block **connects** a `servlet-name` (declared above) to a URL pattern. So any request to `/lifecycle` (relative to the app's context path) is routed to `LifeCycleDemoServlet`. You *must* declare a servlet before you can map it: the mapping refers to the servlet by the nickname you chose.
- The second `<servlet>` block for `greetingServlet` shows an `<init-param>`, an initialization parameter scoped to *only this one servlet* (as opposed to the `<context-param>` above, which is app-wide). We will read this in Section 5 using `ServletConfig`.
- `<load-on-startup>1</load-on-startup>`: normally a servlet is only instantiated (and `init()` called) the first time a request arrives for it. This element tells the container to instantiate it immediately when the application starts up instead, useful when `init()` does important setup work you don't want delayed until the first user happens to hit it. The number is a loading-order priority when multiple servlets use this element (lower numbers load first).
- `<session-config><session-timeout>30</session-timeout></session-config>`: configures how many minutes of inactivity are allowed before a user's session automatically expires, application-wide. We revisit this in Section 9.

### 4.4 The Modern Alternative: `@WebServlet` Annotations

Writing and maintaining `web.xml` for dozens of servlets becomes tedious, and it separates the configuration from the code, so you have to keep two files in sync. Since Servlet API 3.0 (bundled with Java EE 6, released 2009), you can skip `web.xml` almost entirely for basic servlet registration and instead put the configuration directly on the class using the `@WebServlet` annotation.

```java
package com.foodexpress.unit2;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet(
    name = "annotatedGreeting",
    urlPatterns = {"/annotatedGreet"},
    initParams = {
        @javax.servlet.annotation.WebInitParam(name = "defaultLanguage", value = "Marathi")
    }
)
public class AnnotatedGreetingServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String lang = getServletConfig().getInitParameter("defaultLanguage");

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        out.println("<html><body>");
        out.println("<h3>Namaskar! (Language: " + lang + ")</h3>");
        out.println("<p>No web.xml entry was needed for this servlet.</p>");
        out.println("</body></html>");
    }
}
```

#### Line-by-line explanation

- `@WebServlet(...)`: this annotation replaces both the `<servlet>` and `<servlet-mapping>` blocks you would otherwise write in `web.xml`. The container scans all your classes at deployment time looking for this annotation and registers each one automatically.
- `name = "annotatedGreeting"`: equivalent to `<servlet-name>`.
- `urlPatterns = {"/annotatedGreet"}`: equivalent to `<url-pattern>` inside `<servlet-mapping>`. It's an array, so a single servlet can be mapped to multiple URL patterns at once if needed, e.g. `{"/greet", "/hello"}`.
- `initParams = { @WebInitParam(...) }`: equivalent to one or more `<init-param>` blocks, again scoped to just this servlet.
- `getServletConfig().getInitParameter("defaultLanguage")`: exactly the same API call you would use whether the servlet was configured via `web.xml` or via annotation. This is an important point: **once the servlet is registered, `ServletConfig` and `ServletContext` behave identically regardless of which configuration style you used.** Annotations only change *how* you register the servlet, not how you read its configuration afterwards.

> [!tip] Which should you use: web.xml or annotations?
> For small numbers of servlets, `@WebServlet` is faster to write and keeps configuration next to the code, which most teams now prefer. `web.xml` is still valuable when you need to configure something **without recompiling the code** (e.g., changing a URL mapping just before deployment, or configuring things like filters and listeners project-wide), or when working with older Servlet API versions (before 3.0) that don't support annotations at all. In real projects you will often see a mix of both. This workshop, and the syllabus it follows, expects you to be comfortable reading and writing both styles.

---

## 5. `ServletContext` and `ServletConfig`

### 5.1 Analogy: The Whole College vs. Your Own Classroom

> [!example] Analogy: Notice Board vs. Personal Timetable
> Think of your college. There is one big notice board near the main gate that announces things relevant to **every student in the college**: exam dates, holiday announcements, the Wi-Fi password for the whole campus. Every student, no matter which class or department, can walk up and read it. That is like a `ServletContext`: **one per entire web application**, shared by every servlet in that app.
>
> Now think about your own personal timetable, printed just for you and your particular class: it tells you your own room number, your own subject teacher's name. It has nothing to do with the notice board at the gate; it's specific to just you. That is like a `ServletConfig`: **one per individual servlet**, holding configuration meant only for that particular servlet.

### 5.2 The Technical Difference

| Feature | `ServletContext` | `ServletConfig` |
|---|---|---|
| Scope | Entire web application (shared by all servlets) | A single, specific servlet |
| How many exist | Exactly one per deployed application | One per servlet (each servlet gets its own) |
| Configured via | `<context-param>` in `web.xml` | `<init-param>` inside a specific `<servlet>` block, or `@WebServlet(initParams = ...)` |
| How to get it | `getServletContext()` | `getServletConfig()` |
| Typical use | App-wide settings: DB URL, college name, a global counter, sharing objects between servlets via attributes | Servlet-specific settings: a default language for just this one servlet, a file path used only by this servlet |
| Lifetime | From application deployment to application shutdown | Same lifetime as the owning servlet |

![ServletContext (whole application) contains many servlets, each with its own ServletConfig](diagrams/servletcontext_vs_config.png)

### 5.3 Complete Example Using Both

This example continues directly from the `web.xml` in Section 4.3, which already defines `collegeName` as a `<context-param>` and `defaultLanguage` as an `<init-param>` on `greetingServlet`.

```java
package com.foodexpress.unit2;

import java.io.IOException;
import java.io.PrintWriter;

import javax.servlet.ServletConfig;
import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

public class GreetingServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // ServletConfig: configuration belonging ONLY to this servlet
        ServletConfig config = getServletConfig();
        String defaultLanguage = config.getInitParameter("defaultLanguage");

        // ServletContext: configuration/objects shared across the WHOLE app
        ServletContext context = getServletContext();
        String collegeName = context.getInitParameter("collegeName");

        response.setContentType("text/html");
        PrintWriter out = response.getWriter();

        out.println("<html><body>");
        out.println("<h2>Welcome to " + collegeName + "</h2>");
        out.println("<p>This servlet's default language is: " + defaultLanguage + "</p>");
        out.println("<p>ServletContext object identity: " + context.hashCode() + "</p>");
        out.println("<p>ServletConfig object identity: " + config.hashCode() + "</p>");
        out.println("</body></html>");
    }
}
```

#### Line-by-line explanation

- `ServletConfig config = getServletConfig();`: `getServletConfig()` is a method inherited from `GenericServlet` (a parent of `HttpServlet`); it returns the `ServletConfig` object that the container built and passed into this specific servlet's `init()` method.
- `config.getInitParameter("defaultLanguage")`: reads the `<init-param>` we declared *only* inside the `greetingServlet` `<servlet>` block in `web.xml`. If another servlet in the same app also had a parameter named `defaultLanguage`, it would be completely independent: `ServletConfig` parameters never leak between servlets.
- `ServletContext context = getServletContext();`: also inherited, this returns the single, application-wide `ServletContext` object. Every servlet in this web application, `GreetingServlet`, `LifeCycleDemoServlet`, any others, that calls `getServletContext()` receives **the same object**.
- `context.getInitParameter("collegeName")`: reads the `<context-param>` we declared at the top level of `web.xml`, outside any `<servlet>` block, which is why it is visible to every servlet.
- The two `hashCode()` lines are included purely for teaching purposes: if you deploy two different servlets and print `getServletContext().hashCode()` from each, you will see the **same** number, proving it's the same shared object. If you print `getServletConfig().hashCode()` from two different servlets, you will see **different** numbers, proving each servlet has its own private config.

> [!note] ServletContext is also used to share live objects, not just init parameters
> Beyond reading configuration set in `web.xml`, `ServletContext` also has `setAttribute("key", object)` and `getAttribute("key")` methods, letting one servlet store a Java object (e.g., a shared cache, or a counter of total site visits) that any other servlet in the same application can later retrieve. We cover attributes in depth in the next section.

---

## 6. Attributes in Servlets and the `RequestDispatcher` Interface

### 6.1 Why Attributes Exist

Parameters (`request.getParameter(...)`) let a client send data *to* the server. But very often, one piece of server-side code needs to hand data *internally* to another piece of server-side code, for example, a login servlet that verifies a username and password, and then needs to pass the logged-in user's name along to a "welcome page" that will display it. Parameters aren't right for this because they only carry simple strings sent from the browser: you cannot use them to hand over, say, an actual Java `User` object you just built. **Attributes** solve this: they let you store any Java object under a String key, at one of three different scopes, and later retrieve it by that same key.

### 6.2 The Three Attribute Scopes

> [!example] Analogy: A Sticky Note, a Wristband, and a Notice Board
> - **Request scope** is like a sticky note stuck to a single food order ticket in a restaurant kitchen: it travels with that one order as it moves from station to station (chopping, cooking, plating), but the moment that order is served and done, the sticky note is thrown away. It never affects any other order.
> - **Session scope** is like the wristband you get at a water park (we'll return to this analogy fully in Section 8): it stays with *you* across your entire visit, across many different rides (many different requests), until you leave or the wristband expires.
> - **Application (context) scope** is like the notice board at the college gate again: visible to every single visitor, every single session, for as long as the college (the application) is running.

| Scope | Interface | Set with | Get with | Lifetime | Visible to |
|---|---|---|---|---|---|
| Request | `HttpServletRequest` | `request.setAttribute(k, v)` | `request.getAttribute(k)` | One single request (until the response is sent, or the request is forwarded) | Only code processing that one request, including anything it forwards to |
| Session | `HttpSession` | `session.setAttribute(k, v)` | `session.getAttribute(k)` | From login until logout/timeout, for one specific user | Only that one user's requests, across multiple page visits |
| Application | `ServletContext` | `context.setAttribute(k, v)` | `context.getAttribute(k)` | Entire application's lifetime | Every user, every session, every servlet |

![The three attribute scopes, nested from broadest to narrowest](diagrams/attribute_scopes.png)

### 6.3 The `RequestDispatcher`: Forward vs. Include

Once a servlet has finished its own logic, it very often needs to hand control over to another resource, commonly a JSP page that will render the final HTML. The `RequestDispatcher` interface is how a servlet does this internally, on the server, **without** asking the browser to make a brand new request.

There are two distinct operations:

| Aspect | `forward()` | `include()` |
|---|---|---|
| What happens | Control is completely handed off to the target resource; the target produces the entire final response | The target resource's output is inserted into the current response, then control comes back to the original servlet |
| Browser's URL bar | Stays the same as the original request; the browser never even knows a forward happened | Not applicable, same as forward, browser is unaware |
| Who writes the response | Only the target (anything the original servlet had already written before the forward should generally not exist yet) | Both the original servlet and the included resource contribute to the response |
| Typical use case | A login servlet handing off to a "welcome.jsp" page to render the final result | Reusing a common header/footer snippet inside many different pages |
| Real-world analogy | You call a hospital reception desk, they transfer your call directly to the right doctor; you now speak only to the doctor | You call a helpdesk, they briefly patch in a specialist to answer one question, then come back to finish the call themselves |

![forward() hands off control for good; include() borrows output and returns](diagrams/forward_vs_include.png)

> [!note] Forward is server-side, redirect is client-side: a common exam trap
> Do not confuse `RequestDispatcher.forward()` with `response.sendRedirect()`. A forward happens entirely inside the server; the browser's address bar never changes and no new HTTP request is made, the original request/response objects are simply reused. A redirect, by contrast, sends an HTTP 302 status back to the browser, and the browser then makes a **brand new** HTTP request to the new URL; the address bar *does* change, and any request-scoped attributes you set are lost because it is now a completely new request. Use forward when you want to share data invisibly on the server; use redirect when you genuinely want the user's browser to navigate to a new URL (e.g., after a successful form submission, to prevent duplicate submissions on refresh).

### 6.4 Complete Example: Login Servlet Forwarding to a Welcome Page

**File 1: the HTML login form (`login.html`, placed in the web app's root folder):**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Workshop Portal - Login</title>
</head>
<body>
    <h2>Advanced Java Workshop Portal Login</h2>
    <form action="loginServlet" method="post">
        <label for="username">Username:</label>
        <input type="text" id="username" name="username" required>
        <br><br>
        <label for="password">Password:</label>
        <input type="password" id="password" name="password" required>
        <br><br>
        <input type="submit" value="Login">
    </form>
</body>
</html>
```

**File 2: `LoginServlet.java`:**

```java
package com.foodexpress.unit2;

import java.io.IOException;

import javax.servlet.RequestDispatcher;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/loginServlet")
public class LoginServlet extends HttpServlet {

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // Step 1: Read form data submitted by the browser (POST body)
        String username = request.getParameter("username");
        String password = request.getParameter("password");

        // Step 2: Fake authentication check (in a real app, check a database)
        boolean isValid = "tushar".equals(username) && "java123".equals(password);

        if (isValid) {
            // Step 3a: Store data as a REQUEST attribute so welcome.jsp can read it
            request.setAttribute("loggedInUser", username);
            request.setAttribute("welcomeMessage", "Login successful! Welcome to the workshop.");

            // Step 4a: Forward internally to welcome page - browser URL does NOT change
            RequestDispatcher dispatcher = request.getRequestDispatcher("/welcome.jsp");
            dispatcher.forward(request, response);

        } else {
            // Step 3b: Store the error as a request attribute
            request.setAttribute("errorMessage", "Invalid username or password. Please try again.");

            // Step 4b: Forward back to the login page, carrying the error message along
            RequestDispatcher dispatcher = request.getRequestDispatcher("/login.html");
            dispatcher.forward(request, response);
        }
    }
}
```

**File 3: a simple `welcome.jsp` target (shown so the example is complete and runnable; JSP syntax itself is covered in a later unit):**

```html
<%@ page contentType="text/html;charset=UTF-8" language="java" %>
<html>
<body>
    <h2><%= request.getAttribute("welcomeMessage") %></h2>
    <p>Hello, <%= request.getAttribute("loggedInUser") %>! You are now logged in.</p>
</body>
</html>
```

#### Line-by-line explanation

- `<form action="loginServlet" method="post">`: the form submits to the URL `loginServlet` using the POST method, which is why the servlet must override `doPost()` (a GET would call `doGet()` instead, and this servlet doesn't define one; submitting via GET here would produce a 405 Method Not Allowed error).
- `@WebServlet("/loginServlet")`: registers this servlet using the shorthand single-string form of `@WebServlet`, which is equivalent to writing `urlPatterns = {"/loginServlet"}`.
- `String username = request.getParameter("username");`: reads the value the user typed into the `<input name="username">` field from the submitted form. `getParameter()` always returns a `String` (or `null` if the parameter wasn't sent).
- `boolean isValid = "tushar".equals(username) && "java123".equals(password);`: a deliberately simple, hardcoded check standing in for real authentication logic (in a production app this would query a user table in a database, and the password would never be stored or compared in plain text).
- `request.setAttribute("loggedInUser", username);`: this is the key line demonstrating **request-scoped attributes**: we are attaching a piece of data directly onto this specific request object so that whatever we forward to next can read it back.
- `RequestDispatcher dispatcher = request.getRequestDispatcher("/welcome.jsp");`: asks the container for a dispatcher object pointing at `/welcome.jsp`. `getRequestDispatcher()` is a method available on both `HttpServletRequest` and `ServletContext`.
- `dispatcher.forward(request, response);`: this is the actual forward operation: control passes to `welcome.jsp`, which now has full access to the *same* `request` object, including the attributes we just set, and produces the final HTML response. Note `LoginServlet` never itself writes anything to `response.getWriter()`; the target resource is fully responsible for the output.
- In the failure branch, we forward back to `/login.html` and attach an `errorMessage` attribute, though note that `login.html` in this example is static HTML and can't actually read attributes; in a real project you would make this a JSP too, or a servlet, so it could display `${errorMessage}` or `request.getAttribute("errorMessage")`. This is flagged deliberately as something to notice.
- In `welcome.jsp`, `<%= request.getAttribute("welcomeMessage") %>` is a JSP expression that reads the same request attribute we set inside `LoginServlet`, proving the data travelled across from the servlet to the JSP through the forwarded request object, entirely on the server side, invisible to the browser.

> [!warning] Common beginner mistake: expecting attributes to survive a redirect
> If you accidentally used `response.sendRedirect("welcome.jsp")` instead of `dispatcher.forward(...)`, the `loggedInUser` attribute would be lost: a redirect creates a brand-new HTTP request from the browser, and request attributes never survive across separate requests. This exact mistake is extremely common among beginners and is a favourite exam/interview question.

---

## 7. The Filter API

### 7.1 Analogy: Airport Security Before You Reach the Gate

> [!example] Analogy: Every Passenger Passes Through Security First
> Think about an airport. No matter which flight you are boarding, no matter which airline, you pass through the same security checkpoint first: your bag is scanned, your boarding pass is checked, and only then are you allowed to walk toward your gate. Security doesn't care *which* flight you're on; it applies the *same* checks to *every* passenger, before they reach their specific destination.
>
> A **Filter** in the Servlet API is exactly this security checkpoint, but for HTTP requests. It sits *in front of* one or more servlets and can inspect, log, modify, or even block a request before it ever reaches the servlet, and it can also inspect or modify the response on its way back out, before it reaches the browser.

### 7.2 Why Filters Exist

Imagine you need to log every single request that hits your application, or check that every request has a valid login session, or compress every response, or check every request for malicious content. You *could* write that logic at the top of every single servlet's `doGet()`/`doPost()` method, but that means copy-pasting the same code into dozens of servlets, and if you ever need to change the logic, you have to change it everywhere. A **Filter** lets you write that cross-cutting logic exactly **once**, and simply configure which URLs it should apply to. This is a clean separation of concerns: your servlets stay focused purely on their own business logic, while filters handle the shared, repetitive concerns.

### 7.3 The Three Filter Interfaces

- `Filter`: the interface you implement; it has three life cycle-ish methods: `init(FilterConfig)`, `doFilter(request, response, chain)`, and `destroy()`. Notice this mirrors the servlet life cycle almost exactly, and for the same reasons (one filter instance, reused for many requests; the same thread-safety warning from Section 3.2 applies here too).
- `FilterChain`: represents the remaining chain of filters (and, at the very end, the target servlet) still left to execute for this request. Calling `chain.doFilter(request, response)` is what passes control forward; if you forget to call it, the request simply stops there and never reaches the servlet.
- `FilterConfig`: the filter's equivalent of `ServletConfig`: lets a filter read its own `<init-param>` values and access the `ServletContext`.

![A request passing through a chain of filters before reaching the servlet](diagrams/filter_chain.png)

### 7.4 Complete Example: A Logging Filter

```java
package com.foodexpress.unit2;

import java.io.IOException;
import java.time.LocalDateTime;

import javax.servlet.Filter;
import javax.servlet.FilterChain;
import javax.servlet.FilterConfig;
import javax.servlet.ServletException;
import javax.servlet.ServletRequest;
import javax.servlet.ServletResponse;
import javax.servlet.http.HttpServletRequest;

public class LoggingFilter implements Filter {

    private String appName;

    @Override
    public void init(FilterConfig filterConfig) throws ServletException {
        // FilterConfig works just like ServletConfig, but for a filter
        this.appName = filterConfig.getInitParameter("appName");
        System.out.println("[FILTER INIT] LoggingFilter started for app: " + appName);
    }

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        // We cast to HttpServletRequest to access HTTP-specific info
        HttpServletRequest httpRequest = (HttpServletRequest) request;

        long startTime = System.currentTimeMillis();

        System.out.println("[" + LocalDateTime.now() + "] Incoming " + httpRequest.getMethod()
                + " request for: " + httpRequest.getRequestURI());

        // CRITICAL LINE: pass control to the next filter in the chain,
        // or to the target servlet if this is the last filter
        chain.doFilter(request, response);

        // This code runs AFTER the servlet has finished, on the way back out
        long duration = System.currentTimeMillis() - startTime;
        System.out.println("Request to " + httpRequest.getRequestURI()
                + " completed in " + duration + " ms");
    }

    @Override
    public void destroy() {
        System.out.println("[FILTER DESTROY] LoggingFilter for app " + appName + " is shutting down.");
    }
}
```

**Filter mapping in `web.xml`:**

```xml
<filter>
    <filter-name>loggingFilter</filter-name>
    <filter-class>com.foodexpress.unit2.LoggingFilter</filter-class>
    <init-param>
        <param-name>appName</param-name>
        <param-value>UnitTwoDemoApp</param-value>
    </init-param>
</filter>

<filter-mapping>
    <filter-name>loggingFilter</filter-name>
    <url-pattern>/*</url-pattern>
</filter-mapping>
```

#### Line-by-line explanation

- `public class LoggingFilter implements Filter`: unlike servlets, we implement the `Filter` interface directly (there is no convenience base class equivalent to `HttpServlet`, because filters are inherently protocol-agnostic, though in practice, on the web, you almost always cast to the HTTP-specific types as shown below).
- `public void init(FilterConfig filterConfig)`: called once, when the filter is initialized, exactly parallel to a servlet's `init()`. We read our own `appName` init parameter here.
- `public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)`: called for **every** request that matches this filter's URL pattern. Parameters are typed as the generic `ServletRequest`/`ServletResponse` (not the Http-specific versions) because filters can theoretically apply to non-HTTP protocols too, which is why we cast to `HttpServletRequest` on the next line to get access to HTTP-only methods like `getMethod()` and `getRequestURI()`.
- `HttpServletRequest httpRequest = (HttpServletRequest) request;`: a safe cast in virtually all real web applications, since we are running inside a web container processing HTTP traffic.
- `long startTime = System.currentTimeMillis();`: captured before we let the request continue, so we can measure how long the rest of the chain (and ultimately the servlet) takes to respond.
- The first `System.out.println(...)` logs the method and URI of the incoming request. This is the "before" side of the checkpoint, like scanning the passenger's bag on the way in.
- `chain.doFilter(request, response);`: **this is the single most important line in any filter.** It hands control to whatever comes next: either another filter, or (if this is the last filter mapped) the actual target servlet. If you omit this line, the request dead-ends right here and the servlet never runs at all; the browser would simply get an empty or incomplete response, which is a very common beginner bug.
- The code *after* `chain.doFilter(...)` runs only after control returns from the servlet (and any deeper filters), that is, on the way back out. This is what makes filters powerful: the same method can act both before *and* after the actual request handling, exactly like a security checkpoint can, in principle, check you again on the way out.
- `public void destroy()`: called once when the filter is being taken out of service, mirroring a servlet's `destroy()`.
- In `web.xml`, the `<filter>` block declares the filter and its init parameters (identical structure to `<servlet>`), and `<filter-mapping>` connects it to a URL pattern. `<url-pattern>/*</url-pattern>` means "apply this filter to every single URL in the application," the most common choice for a logging filter, since you typically want to log everything.

> [!tip] Filters can also do authentication, not just logging
> The exact same `doFilter()` structure is used to build an authentication filter: check `httpRequest.getSession(false)` for a valid logged-in user attribute; if it's missing, call `((HttpServletResponse) response).sendRedirect("login.html")` and simply **do not call** `chain.doFilter(...)`. This stops the request in its tracks and the protected servlet never runs, exactly like a security guard turning away someone without a valid boarding pass. If the user *is* authenticated, you call `chain.doFilter(request, response)` normally to let them through.

> [!note] You can chain multiple filters
> A single URL can be matched by several `<filter-mapping>` entries at once, e.g., a logging filter, then an authentication filter, then a compression filter, and they execute in the order they are declared in `web.xml` (or, for annotated filters, in a container-specific but consistent order). Each filter's `chain.doFilter()` call is literally what invokes the *next* filter in that chain, which is why the interface is named `FilterChain`.

---

## 8. Cookies and Session Management

### 8.1 Why HTTP Is Stateless, and Why That's a Problem

HTTP was designed so that every single request is completely independent: the server treats each incoming request as if it has never seen that client before, with no memory of any previous request. This is called being **stateless**.

> [!example] Analogy: A Shopkeeper With No Memory
> Imagine walking into a shop, telling the shopkeeper "I'd like to buy a shirt," and they say "okay, what size?" You tell them, they go to fetch it, and by the time they come back, they've forgotten you ever spoke to them and ask "Sorry, who are you and what did you want?" Every single interaction starts from zero. That would make shopping impossible.
>
> That is exactly how a plain HTTP server behaves by default. Every request, even the very next click from the very same user, arrives with no built-in memory of anything that happened before. If you added an item to your cart on Flipkart and clicked "view cart" on the next page, a purely stateless server would have no idea what you added, because it doesn't remember *you* at all between requests.

Statelessness was actually a deliberate design choice: it makes the web simpler and more scalable (any server can handle any request, since no state needs to be kept per client). But real applications clearly *do* need to remember things about a user across multiple requests: their shopping cart, whether they are logged in, their language preference. The solution is to build a "memory" layer *on top of* stateless HTTP, and that is exactly what cookies and sessions do.

### 8.2 Cookies

A **cookie** is a small piece of data that the server sends to the browser, which the browser then stores and automatically sends back with every subsequent request to that same server. Think of it as the server handing the browser a small note that says "next time you talk to me, show me this note so I remember who you are."

![A cookie's round trip: the server sets it once, the browser sends it back every time after](diagrams/cookie_roundtrip.png)

```java
package com.foodexpress.unit2;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.Cookie;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/setLanguage")
public class SetLanguagePreferenceServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String chosenLanguage = request.getParameter("lang");
        if (chosenLanguage == null) {
            chosenLanguage = "English";
        }

        // Step 1: Create a cookie -- a simple name/value pair
        Cookie languageCookie = new Cookie("preferredLanguage", chosenLanguage);

        // Step 2: Configure how long the browser should keep it (in seconds)
        // 30 days = 30 * 24 * 60 * 60 seconds
        languageCookie.setMaxAge(30 * 24 * 60 * 60);

        // Step 3: Make sure the cookie is sent back on every page of the app,
        // not just this one servlet's exact URL
        languageCookie.setPath("/");

        // Step 4: Attach the cookie to the OUTGOING response
        response.addCookie(languageCookie);

        response.setContentType("text/html");
        response.getWriter().println("<html><body>"
                + "<p>Preference saved: " + chosenLanguage + "</p>"
                + "<p>This cookie will now be sent back automatically on every future request.</p>"
                + "</body></html>");
    }
}
```

```java
package com.foodexpress.unit2;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.Cookie;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/readLanguage")
public class ReadLanguagePreferenceServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        String language = "English"; // default if no cookie is found
        Cookie[] cookies = request.getCookies();

        if (cookies != null) {
            for (Cookie c : cookies) {
                if ("preferredLanguage".equals(c.getName())) {
                    language = c.getValue();
                    break;
                }
            }
        }

        response.setContentType("text/html");
        response.getWriter().println("<html><body>"
                + "<p>Reading back your saved preference: " + language + "</p>"
                + "</body></html>");
    }
}
```

#### Line-by-line explanation

- `Cookie languageCookie = new Cookie("preferredLanguage", chosenLanguage);`: creates a cookie object entirely in server memory; the constructor takes a name and a value, both stored as Strings.
- `languageCookie.setMaxAge(30 * 24 * 60 * 60);`: sets the cookie's lifetime, in seconds, telling the *browser* how long to hold onto it before deleting it automatically. If you never call `setMaxAge()`, the cookie is a "session cookie" that the browser deletes as soon as the browser itself is closed.
- `languageCookie.setPath("/");`: controls which URLs within your application will cause the browser to send this cookie back. `"/"` means "every URL in this application"; if you left this unset, the default path is often just the folder the setting servlet lives in, which can cause confusing "why isn't my cookie showing up" bugs.
- `response.addCookie(languageCookie);`: this is the step that actually attaches the cookie to the outgoing HTTP response as a `Set-Cookie` header. The browser reads this header and stores the cookie.
- In `ReadLanguagePreferenceServlet`, `request.getCookies();` returns an array of every cookie the browser sent along with this request (or `null` if there are none at all; always check for `null` before looping, as shown).
- The `for` loop searches for the specific cookie named `"preferredLanguage"` by comparing `c.getName()`, since a request can carry many unrelated cookies (from other parts of the site, or other purposes entirely), you must always search by name rather than assuming a particular position in the array.

> [!warning] Cookies are visible and editable by the user: never store sensitive data in them
> A cookie lives on the user's own browser/machine, and a technically savvy user can view and even edit cookie values directly (browser dev tools make this trivial). Never store a password, a raw account balance, or anything security-sensitive directly inside a cookie's value. This is precisely why login state is normally tracked using a **session** (Section 8.3), where only a random, meaningless session ID sits in the cookie, and the actual sensitive data stays safely on the server.

### 8.3 `HttpSession`

> [!example] Analogy: The Wristband at a Water Park
> When you enter a water park, you get a wristband at the entrance. You don't have to show your ticket again at every single ride; you just show the wristband, and the park staff instantly know it's you, that you've paid, and maybe what package you bought. The wristband itself doesn't *contain* all your details printed on it; it usually just has an ID code. The park's own system, behind the scenes, keeps a record of what that ID code means. If you lose the wristband, or if it's the end of the day and it expires, that ID no longer means anything and you'd need to re-enter through the gate.
>
> A servlet **session** works exactly like this: the container gives the browser a small ID (usually delivered via a cookie named `JSESSIONID`), and the container keeps the *actual* data (your username, your cart, whatever you stored) safely on the server, indexed by that ID. The browser only ever carries around the "wristband," the meaningless-looking ID, never the real data.

```java
package com.foodexpress.unit2;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

@WebServlet("/cart")
public class CartServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // getSession(true) -- the default -- creates a new session if one
        // doesn't already exist for this browser; getSession(false) would
        // instead return null if there's no existing session.
        HttpSession session = request.getSession();

        String item = request.getParameter("item");

        // Read the running item count from the session, defaulting to 0
        Integer itemCount = (Integer) session.getAttribute("itemCount");
        if (itemCount == null) {
            itemCount = 0;
        }

        if (item != null) {
            itemCount++;
            session.setAttribute("itemCount", itemCount);
            session.setAttribute("lastItemAdded", item);
        }

        response.setContentType("text/html");
        response.getWriter().println("<html><body>"
                + "<p>Session ID: " + session.getId() + "</p>"
                + "<p>Items added so far this session: " + itemCount + "</p>"
                + "<p>Last item added: " + session.getAttribute("lastItemAdded") + "</p>"
                + "<p>Session was newly created just now: " + session.isNew() + "</p>"
                + "</body></html>");
    }
}
```

#### Line-by-line explanation

- `HttpSession session = request.getSession();`: asks the container for this browser's session. If the incoming request already carries a valid `JSESSIONID` cookie matching an existing session, the container hands back that same session object (with whatever attributes were previously stored in it). If not, it silently creates a brand-new session and arranges for a `Set-Cookie: JSESSIONID=...` header to be added to the response.
- `Integer itemCount = (Integer) session.getAttribute("itemCount");`: `getAttribute()` returns `Object`, so we cast it to the type we know we stored, `Integer` here. This is the same attribute mechanism from Section 6, just at session scope instead of request scope.
- `if (itemCount == null) { itemCount = 0; }`: on the very first visit, nothing has been stored yet in this session, so we default to zero.
- `session.setAttribute("itemCount", itemCount);`: saves the updated count back into the session, so it will still be there on the *next* request from this same browser.
- `session.getId()`: returns the actual session ID string (the "wristband code" itself), useful here purely to demonstrate that it stays the same across repeated visits from the same browser, and changes if you open the page in a different browser (or an incognito window, which has no cookies and therefore gets a fresh session).
- `session.isNew()`: returns `true` only if this session was just created by *this very call* to `getSession()`; on any later request it will return `false`, since by then the browser is sending back the existing session's cookie.

> [!tip] Reload the page several times to see the difference from Section 3
> Unlike the `requestCount` instance variable trick in Section 3 (which was shared, unsafely, across *all* users), `itemCount` here is stored per session, so two different browsers (or one normal window and one incognito window) hitting `/cart` at the same time will each see their **own** independent count. This is the properly safe way to keep per-user state that Section 3's warning was pointing you towards.

---

## 9. Session Timeout, Session Tracking Techniques, and URL Rewriting

### 9.1 The Four Session Tracking Techniques

Under the hood, `HttpSession` needs *some* way to recognize "this incoming request belongs to the same visitor as that earlier request." The Servlet specification supports four distinct techniques to achieve this recognition. The container tries them, generally in this order of preference, and you as a developer rarely have to pick manually (the container handles it), but you must understand all four conceptually.

| Technique | How it works | Pros | Cons |
|---|---|---|---|
| Cookies | Server sends a `JSESSIONID` cookie; browser automatically sends it back on every subsequent request | Automatic, invisible to the user, works for every page without extra code | Fails if the user has disabled cookies in their browser |
| Hidden form fields | Every HTML `<form>` on the site includes a hidden `<input type="hidden" name="jsessionid" value="...">` carrying the session ID, resubmitted on every form POST | Works even with cookies disabled | Only works across form submissions; plain links (`<a href>`) do not carry the ID, so it breaks for simple navigation |
| URL rewriting | The session ID is appended directly into every URL as a path parameter, e.g. `/cart;jsessionid=A1B2C3D4`, so every link and form carries it along | Works even with cookies disabled, and works for plain links too, unlike hidden fields | Ugly, exposes the session ID in the visible URL (which can then leak via browser history, shared links, or referrer headers), and every single link on every page must be manually encoded |
| SSL sessions | Piggybacks on the secure, encrypted connection (HTTPS/SSL, Secure Sockets Layer) itself, using the SSL/TLS session identifier the connection already establishes, instead of any application-level token | Extremely secure, nothing extra to send at the HTTP level | Only available when the site is served over HTTPS, and ties the "session" concept to the specific secure connection channel, which is less flexible for typical web apps |

![The four session tracking techniques](diagrams/session_tracking_techniques.png)

> [!note] Cookies are the default and by far the most common in practice
> In modern practice, essentially all browsers accept cookies by default, so containers like Apache Tomcat use cookie-based tracking automatically and you rarely need to think about the other three. URL rewriting exists specifically as a **fallback**: if the container detects that a client did *not* send back the expected session cookie (meaning cookies are likely disabled), a well-written application can fall back to encoding the session ID into the URL instead, so that logged-in state still survives even for that user.

### 9.2 URL Rewriting in Practice

The Servlet API gives you two convenience methods, `response.encodeURL(url)` and `response.encodeRedirectURL(url)`, specifically to support URL rewriting *automatically and safely*: they check whether the client's session is already being tracked via a cookie, and only append the `;jsessionid=...` suffix if it genuinely is needed as a fallback. This means you should *always* wrap your links through these methods rather than trying to append the session ID by hand; the container decides for you whether it's actually necessary.

```java
package com.foodexpress.unit2;

import java.io.IOException;

import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
import javax.servlet.http.HttpSession;

@WebServlet("/dashboard")
public class DashboardServlet extends HttpServlet {

    @Override
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        HttpSession session = request.getSession();
        session.setAttribute("visitedDashboard", true);

        // encodeURL() automatically appends ;jsessionid=... to the URL
        // ONLY if the client is not already using cookie-based tracking.
        // NOTE: pass a context-relative path (via getContextPath()), not a
        // leading-slash root path -- "/profile" alone resolves to the SERVER
        // root, not this application's path, and would 404 on any real
        // deployment that isn't running at the server's root context.
        String profileLink = response.encodeURL(request.getContextPath() + "/profile");
        String logoutLink = response.encodeURL(request.getContextPath() + "/logout");

        response.setContentType("text/html");
        response.getWriter().println("<html><body>"
                + "<h2>Dashboard</h2>"
                + "<p>Your session ID: " + session.getId() + "</p>"
                + "<a href=\"" + profileLink + "\">My Profile</a><br>"
                + "<a href=\"" + logoutLink + "\">Logout</a>"
                + "</body></html>");
    }
}
```

#### Line-by-line explanation

- `HttpSession session = request.getSession();`: same as before, obtains (or creates) the session for this user.
- `String profileLink = response.encodeURL(request.getContextPath() + "/profile");`: this is the key call. `getContextPath()` returns the application's own deployment path (e.g. `/unit2-servlets`) so the link points at *this app's* `/profile`, not the server's root; a bare `"/profile"` would silently 404 on any deployment that isn't running at the server root. If the browser is correctly using the `JSESSIONID` cookie, `encodeURL()` then returns that path completely unchanged, no rewriting needed. If the container detects the client is *not* sending the session cookie back (a strong hint that cookies are disabled), it instead returns something like `/unit2-servlets/profile;jsessionid=A1B2C3D4E5F6`, embedding the session ID directly in the link.
- The two `<a href="...">` links use whatever `encodeURL()` produced, meaning the page automatically "does the right thing" regardless of whether the visiting browser supports cookies. This is exactly the fallback behaviour URL rewriting is meant to provide, and it's why you should get in the habit of always calling `encodeURL()` on dynamically generated links rather than writing raw URLs by hand.
- `response.encodeRedirectURL(...)` (not shown above but worth knowing) is the equivalent method to use specifically when building a URL that you are about to pass into `response.sendRedirect(...)`, since redirect URLs are encoded slightly differently under the hood.

### 9.3 Session Timeout

A session cannot be allowed to live forever: if a user logs into their college ERP portal from a shared computer lab and simply walks away without logging out, an eternal session would leave that account permanently accessible to the next person who sits down. **Session timeout** solves this by automatically invalidating a session after a period of inactivity.

There are two ways to configure it:

**1. Application-wide, in `web.xml`** (we already saw this in Section 4.3):

```xml
<session-config>
    <session-timeout>30</session-timeout>
</session-config>
```

This value is in **minutes**, and applies to every session created anywhere in the application, unless overridden individually.

**2. Programmatically, for one specific session, in Java:**

```java
HttpSession session = request.getSession();

// setMaxInactiveInterval() takes SECONDS, not minutes -- a common mix-up
session.setMaxInactiveInterval(15 * 60); // 15 minutes, expressed in seconds
```

You can also force a session to end immediately (e.g., on logout), rather than waiting for a timeout:

```java
HttpSession session = request.getSession(false); // false: don't create one if none exists
if (session != null) {
    session.invalidate();
}
```

> [!warning] `<session-timeout>` is in minutes; `setMaxInactiveInterval()` is in seconds
> This inconsistency between the XML configuration (minutes) and the Java API (seconds) trips up almost every beginner at least once. Double-check your units: setting `session.setMaxInactiveInterval(30)` by mistake (thinking it means 30 minutes) actually configures a timeout of just 30 **seconds**.

> [!tip] "Session expired" errors and how they happen
> When you have been inactive on a website (e.g., you left an IRCTC booking tab open for a long time without clicking anything) and then try to click "Pay Now," you sometimes get an error like "Your session has expired, please log in again." That is this exact mechanism: the server's stored session data was invalidated automatically after the configured timeout elapsed, so when your delayed request finally arrives, the container can no longer find a valid session matching your cookie, and the application has no choice but to treat you as effectively logged out.

---

## 10. Key Terms Glossary

- **HTTP (HyperText Transfer Protocol)**: the protocol (set of rules) browsers and servers use to exchange requests and responses on the web.
- **Servlet**: a Java class that receives an HTTP request and produces an HTTP response, managed by a web container.
- **Web Container / Application Server**: the server-side program (e.g., Apache Tomcat) that manages servlet life cycles, handles raw HTTP parsing, and routes requests to the correct servlet.
- **CGI (Common Gateway Interface)**: an older technology that started a fresh operating system process for every incoming request; slow and heavy, which servlets were designed to replace.
- `HttpServlet`: the convenience base class most servlets extend, providing automatic HTTP-method routing (`doGet()`, `doPost()`, etc.).
- `init()`: the servlet life cycle method called exactly once, before the first request is handled, used for one-time setup.
- `service()`: the method called on every incoming request; `HttpServlet`'s built-in implementation routes to `doGet()`/`doPost()`/etc. based on the HTTP method.
- `destroy()`: the servlet life cycle method called exactly once, when the servlet is being taken out of service, used for cleanup.
- **Race condition**: a bug where multiple threads access/modify shared data (e.g., a servlet instance variable) at the same time, producing unpredictable results.
- `web.xml` (Deployment Descriptor): an XML file at `WEB-INF/web.xml` that configures servlets, filters, and other application settings without touching Java code.
- `@WebServlet`: an annotation that registers a servlet's URL mapping and init parameters directly in the Java class, as an alternative to `web.xml`.
- **WAR (Web Application Archive)**: the packaged, deployable file format (`.war`) for a Java web application.
- `HttpServletRequest`: the object representing an incoming HTTP request, giving access to parameters, headers, cookies, and attributes.
- `HttpServletResponse`: the object used to build the outgoing HTTP response: status code, headers, cookies, and body content.
- `ServletContext`: a single, application-wide object shared by every servlet in a web application, used for app-wide configuration and shared attributes.
- `ServletConfig`: a per-servlet object holding configuration (init parameters) specific to just that one servlet.
- **Attribute**: a named Java object stored at request, session, or application scope, used to pass data internally between parts of a web application.
- `RequestDispatcher`: an interface used to forward or include another server-side resource (servlet or JSP) while processing a request.
- **Forward**: a server-side hand-off of request processing to another resource; the browser's URL never changes and no new HTTP request is made.
- **Include**: inserts another resource's output into the current response, then returns control to the original servlet.
- Redirect (`sendRedirect()`): sends an HTTP status telling the browser to make a brand-new request to a different URL; the address bar changes.
- **Filter**: a component that intercepts requests and responses before/after they reach a servlet, used for cross-cutting concerns like logging or authentication.
- `FilterChain`: represents the remaining sequence of filters (and finally the target servlet) still to be executed for a request.
- `FilterConfig`: a filter's equivalent of `ServletConfig`, providing access to the filter's own init parameters.
- **Cookie**: a small piece of data the server sends to the browser, which the browser stores and automatically resends on future requests to the same server.
- `HttpSession`: a server-side object that stores data associated with one particular user/browser across multiple requests, identified via a session ID (commonly delivered through a `JSESSIONID` cookie).
- **Stateless**: a property of HTTP meaning each request is handled independently, with no built-in memory of previous requests.
- **Session Tracking**: the general term for any technique used to recognize that a series of separate HTTP requests belong to the same user/visit.
- **URL Rewriting**: a session tracking technique that appends the session ID directly into URLs, used as a fallback when cookies are unavailable.
- **SSL/TLS (Secure Sockets Layer / Transport Layer Security)**: the encryption technology underlying HTTPS; also usable as a basis for session tracking via its own connection-level session identifier.
- **Session Timeout**: the period of user inactivity after which a session is automatically invalidated by the container.
- **JSP (JavaServer Pages)**: a later technology (covered in a future unit) built on top of the servlet model, allowing HTML-like pages with embedded Java logic.
- **JSON (JavaScript Object Notation)**: a lightweight, text-based data format commonly used for API responses; servlets can produce JSON just as easily as HTML.

---

## 11. Summary

- Servlets exist because older technologies like CGI started a brand-new, heavyweight process for every single HTTP request; a servlet, by contrast, is created **once** and reused for many requests, making the whole model far more efficient.
- The servlet life cycle has three phases managed entirely by the web container: `init()` (once), `service()`/`doGet()`/`doPost()` (once per request, potentially on many concurrent threads), and `destroy()` (once). Because a single servlet instance serves many concurrent users, **instance variables must never hold per-request or per-user data**; use local variables instead.
- `HttpServletRequest` and `HttpServletResponse` are the core objects for reading incoming data and building outgoing responses; the HTTP method of a request (GET, POST, PUT, DELETE, etc.) determines which `doXxx()` method the container calls.
- A servlet can be registered either the classical way, using `<servlet>`/`<servlet-mapping>` entries in the `web.xml` deployment descriptor, or the modern way, using the `@WebServlet` annotation directly on the class; both ultimately produce identical runtime behaviour.
- `ServletContext` provides application-wide configuration and shared storage (one instance for the whole app), while `ServletConfig` provides configuration scoped to just one individual servlet (one instance per servlet).
- Attributes let server-side code pass Java objects between components at three different scopes, request, session, and application, matching the "sticky note / wristband / notice board" analogy respectively. `RequestDispatcher.forward()` hands off processing entirely to another resource on the server (URL unchanged), while `.include()` inserts another resource's output and then returns control; both differ fundamentally from `sendRedirect()`, which triggers a brand-new browser request.
- Filters implement the `Filter` interface and intercept requests/responses before and after they reach a servlet, ideal for cross-cutting concerns like logging, authentication, and compression. Calling `chain.doFilter()` is mandatory to let the request continue down the chain; omitting it stops the request entirely.
- HTTP is stateless by design, so cookies and `HttpSession` exist specifically to fake persistent memory of a user across many separate requests. Cookies live on the client and should never carry sensitive data directly; sessions live on the server, identified to the browser only via an opaque ID (usually delivered through a `JSESSIONID` cookie).
- There are four session tracking techniques, cookies, hidden form fields, URL rewriting, and SSL sessions, with cookies being the default in almost all real deployments, and URL rewriting (via `response.encodeURL()`) serving as the standard fallback when cookies are unavailable.
- Session timeout is configured in minutes via `<session-timeout>` in `web.xml`, or in seconds via `session.setMaxInactiveInterval()` in Java, a unit mismatch that is a very common source of bugs.

---

## 12. Self-Check Questions

1. Explain, using the CGI-versus-servlet comparison, why servlets are considered more efficient than the older process-per-request model.
2. Walk through the three servlet life cycle methods in order, stating exactly how many times each one is called during a servlet's entire lifetime and why.
3. Why is it dangerous to store per-user data in a servlet's instance variable? What should you use instead, and why does that fix the problem?
4. Write (in words, not code) the two configuration steps required to map a URL pattern like `/orders` to a servlet class called `OrderServlet`, first using `web.xml`, then using an annotation.
5. What is the difference in scope and lifetime between `ServletContext` and `ServletConfig`? Give one realistic example of information that belongs in each.
6. A servlet sets a request attribute and then calls `RequestDispatcher.forward()` to another servlet. Would that same attribute still be available if `sendRedirect()` had been used instead? Explain why or why not.
7. Describe, step by step, what happens inside a chain of three filters mapped to the same URL when the second filter forgets to call `chain.doFilter()`.
8. Why is HTTP described as "stateless," and what real-world problem does this create for something like an online shopping cart?
9. Compare cookies and `HttpSession` in terms of where the actual data is stored, and explain why sensitive data (like a password) should never be placed directly inside a cookie.
10. List the four session tracking techniques and explain, for each one, one specific scenario in which it would be the most appropriate (or the only working) choice.
