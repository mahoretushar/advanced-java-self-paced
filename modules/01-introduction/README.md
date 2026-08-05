---
title: "Unit 1: Introduction to Advanced Java, Networking & Web Fundamentals"
workshop: "Advanced Java Workshop"
unit: 1
faculty: "Prof. Tushar Mahore"
source_syllabus: "MIT ADT University, School of Engineering and Sciences (SOES)"
---

# Module 1: Introduction to Advanced Java, Networking & Web Fundamentals

> Self-paced module 1 of 2  |  Advanced Java: Self-Paced Track
> Prepared by Prof. Tushar Mahore

**When you finish this module:** work through [`assignments/01-introduction.md`](../../assignments/01-introduction.md) (10 questions, easy to moderate) before moving to [Module 2: Servlets](../02-servlets/README.md).

---

## 1. Introduction and Learning Objectives

Imagine you have just finished learning Core Java. You can write classes, create objects, use inheritance, catch exceptions, and store data in `ArrayList`s and `HashMap`s. You feel confident. Then somebody hands you a task: "Build a college admission portal where 5,000 students can log in at the same time, apply for courses, upload documents, make fee payments, and get email confirmations, and it should never lose anyone's data even if the server restarts."

Suddenly, everything you learned in Core Java feels like it is not enough. Core Java taught you how to write a *program that runs on one computer, does one job, and stops*. But the admission portal is not one program. It is a **system**: many computers talking to each other over a network, a database storing information permanently, a web browser as the front door, and rules about who is allowed to see what.

This is exactly the gap that **Advanced Java** (sometimes called **J2EE**, short for **Java 2 Platform, Enterprise Edition**, and today known as **Jakarta EE**) fills. It is not a "harder version" of Java. It is a **collection of extra tools, libraries, and rules** built on top of Core Java that let you build large, multi-user, networked, web-facing applications.

Think of Core Java as knowing how to cook a meal for yourself in your own kitchen. Advanced Java is what you need to know to run a restaurant that serves hundreds of customers a day, takes orders from multiple counters at once, keeps a stock ledger, and never mixes up two customers' orders. The cooking skill (Java syntax, OOP, exceptions, collections) stays exactly the same. What changes is the *scale, coordination, and infrastructure* around it.

This unit is the foundation for the rest of the workshop. Before we touch Servlets, JSP (JavaServer Pages), JDBC (Java Database Connectivity), or Spring in later units, you need to understand:

- How real Java programs are structured to run on a network,
- How the web actually works under the hood (HTTP),
- What "enterprise" and "n-tier" really mean,
- And how to write raw networked Java code using sockets, because every web framework you will use later is, underneath, built on exactly this.

### Learning Objectives

By the end of this unit, you should be able to:

1. Explain what "Advanced Java" / Java EE means, and how it differs from and builds upon Core Java.
2. Explain, in plain language, why OOP concepts (encapsulation, inheritance, polymorphism, interfaces) matter even more in large enterprise and web systems than in small programs.
3. List real-world categories of applications built using Advanced Java, with examples.
4. Describe the relationship between the JVM (Java Virtual Machine), JRE (Java Runtime Environment), and JDK (Java Development Kit), and explain how Java achieves "write once, run anywhere."
5. Define what makes an application "enterprise-grade" (scale, multi-user access, security, transactions, integration with other systems).
6. Explain n-tier architecture (presentation, business/logic, data tiers) using a real-world example such as an online food ordering system.
7. Explain the HTTP request/response cycle, common HTTP methods, status codes, and headers from first principles.
8. Distinguish a web server from an application server, and explain what a web/servlet container does.
9. Write, compile, and explain a complete working TCP client-server program in Java using `Socket` and `ServerSocket`.
10. Write, compile, and explain a complete working UDP client-server program in Java using `DatagramSocket` and `DatagramPacket`, and correctly decide when to use TCP versus UDP.
11. Use the `URL` and `InetAddress` classes in Java to fetch web content and perform DNS (Domain Name System) lookups.

---

## 2. From Core Java to Advanced Java

### 2.1 What Does "Advanced Java" Actually Mean?

**Analogy first.** Suppose you learn to ride a bicycle. That is a genuinely useful, complete skill: you can go to the market, visit a friend, get exercise. Core Java is like that bicycle: with just `class`, `object`, `if`, `for`, `ArrayList`, and `try-catch`, you can already write real, working programs.

Now imagine you need to move goods for a business: hundreds of packages, multiple cities, multiple drivers, tracking, invoices, and customer complaints to handle. A bicycle cannot do that job. You need trucks, warehouses, a booking system, GPS tracking, and a support team. You still need to know how to drive (the bicycle skill transfers: steering, balance, traffic rules), but you now need an entire *logistics system* around that core skill.

**Advanced Java is the logistics system built around Core Java.** Formally:

- **Core Java (Java SE, Standard Edition)** gives you the language itself: classes, objects, inheritance, exceptions, collections, threads, file I/O (Input/Output), and a small "core" set of libraries. It is designed to build standalone desktop or command-line applications, and it runs on a single machine.
- **Advanced Java (Java EE, Enterprise Edition, now called Jakarta EE)** is a much larger set of **specifications** (rulebooks) and **APIs** (Application Programming Interfaces, pre-built code you can call) layered on top of Java SE, specifically designed for building large, distributed, multi-user, networked, web-based, and transactional applications. It includes technologies such as Servlets, JSP, JDBC, EJB (Enterprise JavaBeans), JMS (Java Message Service), and, in the modern ecosystem, frameworks like Spring that build on these ideas.

> [!note]
> Java EE was renamed to **Jakarta EE** in 2018 when Oracle transferred it to the Eclipse Foundation. In industry job postings and older textbooks, you will still see "J2EE" (an even older name from Java 1.2/1.3 era) and "Java EE" used interchangeably with "Jakarta EE." They all refer to the same enterprise Java family. In this workshop we will mostly say "Advanced Java" or "Java EE" for simplicity, since that matches how most Indian college syllabi (including this one) refer to it.

### 2.2 Why Does This Gap Even Exist?

A Core Java program you wrote in college, say a bank account simulator that runs in one `main()` method, has one user (you), runs on one machine, and stops when the program ends; nothing is saved unless you write it to a file yourself.

A real bank's system must:

- Serve **thousands of users at the same time** (multi-user, concurrent access),
- Run continuously, **24×7**, without one user's mistake crashing it for everyone else,
- Talk to **other systems** over a network (ATMs, mobile apps, other banks, and the RBI's, that is, the Reserve Bank of India's, clearing systems),
- **Never lose money** even if the server crashes mid-transaction (this needs "transactions," a concept we will cover in §5),
- Enforce **security**, deciding who can see whose account,
- Store data **permanently** in a database, not in memory.

None of this is covered by Core Java syntax alone. You need networking APIs to let machines talk to each other, web technologies to let a browser or app be the front door, database connectivity to persist data safely, and container/server infrastructure to manage thousands of simultaneous requests reliably. That combined toolkit is Advanced Java, and it is exactly what this five-unit workshop builds up, unit by unit.

### 2.3 OOP Concepts Recap: Why They Matter *More* in Enterprise Systems

You already know OOP (Object-Oriented Programming) from Core Java. We will not re-teach it from scratch. Instead, let's connect each pillar to *why it becomes critical, not just nice-to-have,* once a system grows to enterprise scale.

**Analogy first.** Think of a large hospital. It has many departments: reception, pharmacy, radiology, billing. Each department has clear boundaries (you don't let a random visitor walk into the pharmacy's storeroom), each new department can be modeled on an existing one with small changes (a new "Day Care Ward" can reuse most of what "General Ward" already does), and different departments can respond to the same instruction ("Admit this patient") in their own way. This is exactly encapsulation, inheritance, and polymorphism at the scale of an organisation, not just a class file.

- **Encapsulation** (hiding internal data behind controlled access, private fields with public getters/setters, or better, meaningful methods): In a small program, if you accidentally corrupt a variable, only you suffer. In an enterprise system with 50 developers touching the same codebase, encapsulation is what stops one team's careless code from corrupting another team's data. It is the difference between a hospital where any visitor can walk into the ICU (Intensive Care Unit) and touch equipment, versus one where only authorised staff can, through a clearly defined door and procedure.

- **Inheritance** (a class reusing and extending another class's structure and behaviour): Enterprise systems have huge amounts of near duplicate logic. For example, a `SavingsAccount` and a `CurrentAccount` in a bank share 90% of their behaviour. Inheritance (and its cousin, interface implementation) lets large teams avoid copy pasting that 90%, which matters enormously when a bug fix needs to happen in one place, not fifty.

- **Polymorphism** (the same method call behaving differently depending on the actual object type): In frameworks like Spring (which we will study later in this workshop), your code very often calls a method on an *interface* type without knowing or caring which concrete class is actually running underneath. This is what allows a web application to swap a "test" database connection for a "real" production database connection without changing a single line of business logic: pure polymorphism, at enterprise scale.

- **Interfaces / Abstraction** (a contract describing *what* something does without saying *how*): Enterprise Java is built almost entirely around interfaces. Servlets are written against the `HttpServlet` interface/class family, JDBC code is written against `Connection`, `Statement`, and `ResultSet` interfaces (not against Oracle-specific or MySQL-specific classes). This means the same code can run against different databases or different servers with minimal changes, a direct real-world payoff of abstraction.

![The four pillars of OOP, and what each one buys you at enterprise scale](diagrams/oop_pillars.png)

> [!tip]
> A useful mental shortcut for this whole workshop: almost every "advanced" Java technology you learn from here on is just OOP principles applied at the scale of *many machines and many developers*, instead of one file on one laptop. If a new concept feels confusing, ask yourself "which OOP pillar is this really just a bigger version of?"

---

## 3. Applications and Real-World Uses of Advanced Java

Before diving into architecture, it helps to see *where* all this is actually used, so the rest of the unit doesn't feel abstract.

- **Banking and financial systems**: core banking software (account management, fund transfers), payment gateways, and systems behind ATMs. Banks favour Java EE for its maturity, strong transaction support, and security track record. Examples of real systems built on Java EE technology stacks include large-scale banking cores used by public and private sector banks in India.
- **E-commerce platforms**: product catalogues, shopping carts, order processing, and payment integration for sites that need to handle huge numbers of simultaneous shoppers, especially during sales.
- **Government and citizen-service portals**: large Indian examples include IRCTC (Indian Railway Catering and Tourism Corporation) for train ticket booking, e-governance portals, and university/college ERP (Enterprise Resource Planning) systems, all of which need to support thousands of concurrent users, secure logins, and integration with payment and SMS/email systems.
- **Insurance and telecom billing systems**: systems that must process millions of records, generate bills, and integrate with multiple partner systems reliably.
- **Enterprise resource planning (ERP) and HR (Human Resources) systems** used inside large companies to manage inventory, payroll, and workflows across departments.
- **Web-based college/university portals**: admission systems, examination result portals, fee payment systems. This is a category many of you may end up building as project work.

> [!example]
> When you book a train ticket on IRCTC during the Tatkal rush, you are hitting a system designed to survive an enormous, sudden spike in concurrent users, process a payment, reserve a seat without double-booking it, and confirm your booking, all reliably. This is a textbook enterprise application: high concurrency, transactions, security, and integration (with payment gateways and SMS gateways) all at once. It's the kind of system Advanced Java was built for.

---

## 4. Java Architecture: JVM, JRE, and JDK

### 4.1 The Problem: "Write Once, Run Anywhere"

**Analogy first.** Imagine you write a letter in English and want to send it to friends in France, Japan, and Germany, each of whom only reads their own language. Normally you'd need three different letters. But imagine instead there was a universal translator standing at each friend's door: you write the letter once, in one universal format, and each translator converts it into what their reader understands. You wrote once; it works everywhere.

This is precisely the problem Java was designed to solve for software: in the 1990s, a program compiled for Windows would not run on Solaris or Mac hardware without being rewritten, because different operating systems and hardware understand different low-level machine instructions. Java's solution was to introduce a "universal translator" that sits between your compiled code and every different machine: the **JVM (Java Virtual Machine)**.

### 4.2 JDK, JRE, and JVM: The Three Layers

These three terms are used loosely in casual conversation, but they mean three distinct, nested things. Think of them as three concentric boxes, from innermost to outermost:

1. **JVM (Java Virtual Machine)**: the innermost engine. It is *not* a physical machine; it's a program that knows how to read and execute **bytecode** (the `.class` files produced when you compile Java source code) and translate those instructions into the actual machine code your specific operating system and CPU understand, on the fly. There is a different JVM implementation for Windows, Linux, macOS, and so on, but each one understands the *same* bytecode format. That is the "translator standing at the door" from our analogy.

2. **JRE (Java Runtime Environment)**: the JVM plus the standard **class libraries** (like `java.lang`, `java.util`, `java.net`, and so on) and other supporting files needed to actually *run* a Java program. If you only want to *run* Java applications (not write/compile new ones), the JRE is all you need, like installing a media player just to *watch* videos, not edit them.

3. **JDK (Java Development Kit)**: the JRE plus the **development tools**: the compiler (`javac`), the debugger, the documentation generator (`javadoc`), and other utilities needed to actually *write and compile* Java programs. If the JRE is a media player, the JDK is the full video editing studio: it includes the player (JRE) plus the cameras and editing software to create new content.

![JDK contains JRE contains JVM: three nested layers, each adding capability](diagrams/jdk_jre_jvm.png)

### 4.3 How "Write Once, Run Anywhere" (WORA) Actually Happens

1. You write `HelloWorld.java`, plain text, human-readable Java source code.
2. The **compiler** (`javac`, part of the JDK) compiles it into `HelloWorld.class`: **bytecode**, a platform-neutral set of instructions. This bytecode is *not* the machine code of any specific CPU; it is an intermediate format only the JVM understands.
3. You (or anyone else, on any operating system) run `java HelloWorld`. The **JVM** installed on that specific machine reads the bytecode and translates it into instructions the local operating system and CPU actually understand, executing it.

Because step 2 produces the *same* `.class` file regardless of which OS compiled it, and every OS has its *own* JVM that can read that same bytecode, the exact same compiled file runs unmodified on Windows, Linux, or macOS. You compiled once; it runs anywhere a JVM exists.

> [!warning]
> A very common beginner mix-up: people say "Java programs are platform-independent" and think this means the JVM itself is platform-independent. It is the opposite. The JVM is deliberately platform-*dependent* (a different JVM build for each OS/CPU combination) *precisely so that* the bytecode running on top of it can be platform-*independent*. The specialization happens at the JVM layer so it doesn't have to happen at your code layer.

---

## 5. Enterprise Application Concepts

### 5.1 What Makes an Application "Enterprise"?

**Analogy first.** Compare a small tea stall to a large restaurant chain like a well-known QSR (Quick Service Restaurant) brand. The tea stall is run by one person, serves a handful of customers at a time, uses a notebook for accounts, and if it closes for a day, only a few regulars are inconvenienced. The restaurant chain has centralized inventory across hundreds of outlets, must handle thousands of orders simultaneously across the country, needs strict food-safety and payment security standards, must integrate with delivery apps, and cannot afford to lose a single confirmed order even if one branch's system has a glitch.

An "enterprise application" is the software equivalent of that restaurant chain, not the tea stall. Formally, an application is considered **enterprise-grade** when it must handle most or all of the following:

- **Scale**: it must support a large and often unpredictable number of simultaneous users (thousands to millions), not just one or a handful.
- **Multi-user, concurrent access**: many people reading and writing data at the *same time* without corrupting each other's work (e.g., two students should never be allotted the same hostel room because their requests arrived at the same second).
- **Security**: authentication (proving who you are, e.g., login) and authorization (controlling what you're allowed to do once logged in), plus protecting sensitive data (passwords, card numbers) both while stored and while traveling over the network.
- **Transactions**: a way of guaranteeing that a multi-step operation either completes *entirely* or *not at all*. Example: transferring money from Account A to Account B involves two steps (debit A, credit B); if the system crashes after debiting A but before crediting B, money would simply vanish. Enterprise systems use transactions to guarantee this can never happen: both steps succeed together, or both are rolled back together.
- **Integration**: the ability to talk to *other* systems: payment gateways, SMS/email services, other banks, government databases, third-party APIs.
- **Reliability and availability**: the system should keep running (or fail gracefully and recover) even under heavy load or partial hardware failure, since real businesses cannot tolerate long downtime.

> [!note]
> None of these six properties are things Core Java gives you automatically. They are properties of the overall *system design*, and Advanced Java provides the specific tools (Servlets for handling many concurrent web requests, JDBC transactions for the money-transfer example, security APIs for authentication, JMS for integration) that make building such systems practical instead of something you'd have to invent from scratch every time.

---

## 6. n-Tier Application Architecture

### 6.1 The Restaurant / Food-Delivery Analogy

**Analogy first.** Think about ordering food through an app like Swiggy or Zomato.

- You (the customer) interact only with the **app on your phone**. You never see the kitchen or the delivery logistics. This is the **presentation** layer: what you *see and touch*.
- Behind the app, there is **business logic** deciding things: is this restaurant open right now? Is this address within the delivery radius? What is the final price after the discount coupon? Should this order be assigned to a nearby delivery partner? This decision-making doesn't happen on your phone. It happens on Swiggy's servers. This is the **business/logic** layer: the *rules and decisions*.
- Finally, somewhere, all the actual data lives permanently: the restaurant's menu and prices, your order history, the delivery partner's location, your saved addresses. This is the **data** layer: *where information is stored*.

Crucially, these three concerns are kept *separate*. The delivery-radius rule can change without redesigning the app screen. The app's colour scheme can be redesigned without touching how orders are stored. This separation is exactly what **n-tier architecture** formalizes for software systems in general.

### 6.2 The Three (or More) Tiers, Formally

1. **Presentation Tier**: what the user directly sees and interacts with: a web page rendered in a browser, a mobile app screen, or a desktop GUI (Graphical User Interface). Its job is to display information and collect user input, not to make business decisions or talk to the database directly.
2. **Business / Logic Tier**: the "brain" of the application. It contains the rules: validating input, calculating prices, checking permissions, deciding what happens next. In Java EE, this is typically implemented using Servlets, JSP, and business logic classes (and later in this workshop, Spring components/services).
3. **Data Tier**: where information is stored permanently, usually a relational database (e.g., MySQL, Oracle, PostgreSQL) accessed via JDBC. Its job is only to store and retrieve data reliably, not to decide *what* the data means for the user.

Some systems add a fourth explicit layer between presentation and data (an application-server/integration layer), which is why you will sometimes hear "3-tier" and "n-tier" used almost interchangeably. "n-tier" simply generalizes the idea to "however many layers make sense for this system," while 3-tier is the most common concrete case.

![The three tiers of an n-tier application, using an online food-ordering example](diagrams/ntier_architecture.png)

### 6.3 Why Bother Separating Them?

- **Independent change**: the college can redesign the student portal's look (presentation) without touching how marks are calculated (business logic) or how they are stored (data).
- **Reusability**: the same business logic and data tier can serve a web app *and* a mobile app *and* an admin dashboard, each with a different presentation tier.
- **Security**: the data tier can be locked away on an internal network, reachable only through the business tier, so a hacker who compromises the presentation tier alone cannot directly reach the raw database.
- **Scalability**: under heavy load, you can add more servers just for the presentation or business tier without needing to duplicate the (usually harder to scale) data tier.

> [!example]
> In an online food ordering system: the presentation tier is the app screen showing the menu; the business tier checks "is this restaurant currently accepting orders?" and "does this coupon code apply?"; the data tier stores the restaurant's menu, your order, and your payment record. If Swiggy wants to add a new "schedule for later" feature, they primarily change the business tier's rules and the presentation tier's screen. The underlying database structure for storing an order barely needs to change.

---

## 7. HTTP Protocol Fundamentals

Everything on the web, every browser tab, every app pulling data from a server, ultimately runs on top of one protocol: **HTTP (HyperText Transfer Protocol)**. Since Advanced Java's web technologies (Servlets, JSP, and later Spring MVC) are essentially "Java code that speaks HTTP," you need to understand HTTP itself *before* any of those make sense.

### 7.1 The Postal Letter Analogy

**Analogy first.** Imagine you write a formal letter to a government office requesting a document. Your letter has a fixed structure: an address on the envelope (where it should go), a subject/heading (what you want), and a body (details of your request). The office reads your letter, processes your request, and sends back a reply, also with a fixed structure: their letterhead, a status line ("your request has been approved" or "your request is rejected because..."), and the actual document or explanation.

HTTP formalizes exactly this pattern for computers talking over the internet: a **client** (usually a browser) sends a **request** with a fixed structure to a **server**, and the server sends back a **response** with a fixed structure. This is called the **request-response cycle**, and it happens millions of times a second across the internet.

### 7.2 The Request-Response Cycle

1. You type `https://www.foodexpress.example` into your browser (or click a link).
2. The browser (the **client**) opens a network connection to the server hosting that website and sends an **HTTP request**, a structured text message asking for a specific resource (e.g., the homepage).
3. The server receives the request, processes it (maybe reading a file, maybe running a Java Servlet, maybe querying a database), and sends back an **HTTP response**, another structured text message containing a status ("found it," "not found," "error") and, usually, the actual content (HTML, JSON, an image, etc.).
4. The browser receives the response and renders it (draws the web page on your screen).

Crucially, HTTP is (by default) **stateless**: each request-response cycle is independent; the server does not automatically "remember" you between two separate requests unless something extra (like cookies or sessions, which we will study when we cover Servlets) is used to link them.

![The HTTP request-response cycle between a browser and a server](diagrams/http_request_response.png)

### 7.3 HTTP Methods (Verbs)

HTTP requests declare *what kind of action* they want using a **method** (also called a "verb"):

| Method | Purpose | Real-world analogy |
|---|---|---|
| `GET` | Retrieve/read data, should not change anything on the server | Asking a librarian to *show* you a book |
| `POST` | Send new data to the server, often creates something new | Submitting a filled admission form |
| `PUT` | Update/replace an existing resource entirely | Replacing your entire profile with a new one |
| `PATCH` | Partially update an existing resource | Updating only your phone number, not your whole profile |
| `DELETE` | Remove a resource | Requesting your library membership be cancelled |
| `HEAD` | Like GET, but only asks for headers, not the actual content | Asking "is this book available?" without asking to see it |

> [!tip]
> A simple rule of thumb used constantly in real projects: `GET` should be *safe* (never changes data, you should be able to refresh a `GET` page endlessly without side effects) and `POST`/`PUT`/`DELETE` are the ones that *change* something. This distinction matters a lot once you build Servlets, because using `GET` for an action that changes data (like "delete my account") is considered a serious design mistake.

### 7.4 HTTP Status Codes

Every HTTP response includes a three-digit **status code** telling the client what happened, grouped by their first digit:

| Range | Meaning | Common examples |
|---|---|---|
| 1xx | Informational | 100 Continue |
| 2xx | Success | 200 OK, 201 Created |
| 3xx | Redirection | 301 Moved Permanently, 302 Found |
| 4xx | Client error (you did something wrong) | 400 Bad Request, 401 Unauthorized, 404 Not Found |
| 5xx | Server error (server did something wrong) | 500 Internal Server Error, 503 Service Unavailable |

> [!example]
> When you visit a broken link on a website and see "404 Page Not Found," that "404" is literally the HTTP status code the server sent back. It means "I understood your request, but the resource you asked for does not exist." When a college portal shows "500 Internal Server Error" during result day due to heavy traffic, the server itself has crashed or hit a bug while trying to process your request.

### 7.5 HTTP Headers

Both requests and responses can carry extra metadata called **headers**, key-value pairs describing details about the message, separate from the actual content ("body"). Just like a courier package has labels on the outside (sender address, weight, "fragile" warning) separate from the actual item inside, HTTP headers describe the message without being part of the main content.

Common examples: `Content-Type` (tells the receiver what kind of data this is, e.g., `text/html` or `application/json`), `Content-Length` (size of the body), `Authorization` (credentials/token for accessing protected resources), `Cookie`/`Set-Cookie` (used for remembering a user across requests), and `User-Agent` (tells the server what browser/device is making the request).

A raw HTTP request roughly looks like this on the wire (simplified):

```txt
GET /students/marks?rollno=2201 HTTP/1.1
Host: portal.foodexpress.example
User-Agent: Mozilla/5.0
Accept: text/html

```

And a response:

```txt
HTTP/1.1 200 OK
Content-Type: text/html
Content-Length: 1024

<html>...the actual web page content...</html>
```

We will write actual Java code that constructs and parses messages like these when we build Servlets in a later unit, but note that even our raw TCP socket examples later in this unit are, at their core, sending and receiving plain text just like this.

---

## 8. Web Application Concepts

### 8.1 What Is a "Web Application"?

A **web application** is software that runs on a server and is accessed by users through a web browser (or another HTTP client) over a network, rather than being installed directly on the user's own machine. Contrast this with a traditional **desktop application** (like a Notepad or offline billing software installed on one PC) which runs entirely on the local machine and typically doesn't need a network connection.

**Analogy first.** A desktop app is like cooking a meal entirely in your own kitchen using your own ingredients: self-contained, no delivery needed. A web application is like ordering that same meal from a restaurant's kitchen (the server): you (the client) place a request, the kitchen prepares it, and it's delivered to you. You don't need your own stove (the application's actual logic and data); you just need a way to place an order (a browser) and receive the result.

### 8.2 Client vs Server

- The **client** is the program that *initiates* a request, usually a web browser (Chrome, Firefox) or a mobile app.
- The **server** is the program that *listens* for requests and sends back responses. It holds the actual application logic and, usually, the connection to a database.

This client-server relationship is not unique to the web. We will see it again, in its rawest and most literal form, in §10 and §11 when we write TCP and UDP socket programs by hand.

### 8.3 Static vs Dynamic Content

- **Static content** is fixed: the exact same file is sent to every visitor, unchanged, until someone manually edits it. A plain `.html` file describing "About Us" that never changes is static content.
- **Dynamic content** is generated *on the fly*, often different for each request or each user. Your college result page, generated based on *your specific* roll number at the moment you request it, is dynamic content. It did not exist as a ready-made file before you asked for it; a program (in our workshop's case, ultimately a Servlet or JSP) built that HTML in response to your specific request.

> [!note]
> This static-vs-dynamic distinction is exactly *why* Servlets and JSP exist. A plain web server (see §9) is perfectly capable of serving static HTML files as-is. The moment you need content that depends on program logic and data, such as "show *this* student's *own* marks," you need a program running on the server to generate that HTML dynamically for each request. That program is precisely what a Servlet is, which we will study in Unit 2.

---

## 9. Web Containers and Application Servers

### 9.1 The Problem a Container Solves

Suppose you write a Java class whose job is to generate an HTML page showing a student's marks when requested. That's great, but who actually:

- Listens on the network for incoming HTTP requests?
- Parses the raw HTTP text into something your Java code can use easily?
- Creates a new instance (or reuses one) of your class to handle *this* particular request?
- Manages hundreds of such requests arriving *at the same time* without your class needing to write its own multi-threading code?
- Converts your class's output back into a properly formatted HTTP response and sends it back over the network?

Writing all of that yourself, every single time, for every web application, would be enormously repetitive and error-prone. This is exactly the job of a **web container** (also called a **servlet container**): a piece of software that handles *all* the network/HTTP plumbing so that your Java code (a Servlet) only has to focus on the actual business logic: "given this request, produce this response."

**Analogy first.** Think of a large exam hall during a university exam. The exam hall organisers (the container) handle seating arrangements, verifying hall tickets at the door, distributing question papers, managing time, and collecting answer sheets. As a student (your Servlet code), all *you* need to do is answer the questions. You don't need to worry about who checks ID cards or how invigilators are assigned to rooms. The container handles the surrounding infrastructure so your code can focus purely on its actual job.

### 9.2 Web Server vs Application Server

These two terms are often confused, so it's worth being precise:

| Aspect | Web Server | Application Server |
|---|---|---|
| Primary job | Serve **static content** (HTML, CSS, images) and handle basic HTTP request/response | Run **dynamic business logic**, execute Servlets/JSP/EJB, manage transactions, connect to databases, handle security |
| Typical content | Fixed files | Content generated by running Java code |
| Examples | Apache HTTP Server, Nginx | JBoss/WildFly, GlassFish, WebLogic (Oracle), WebSphere (IBM) |
| Does it run a full Java EE stack? | No (usually not) | Yes, implements the full Java EE / Jakarta EE specification (EJB, JMS, JTA transactions, etc.) |

**Tomcat** sits in an interesting middle position: it is technically a **servlet/JSP container** (sometimes loosely called a "web server + container" or even a "lightweight application server"). It can serve static files *and* run Servlets/JSP, but it does *not* implement the full Java EE specification (no built-in EJB container, no JMS by default). For most modern web applications, including everything we build in this workshop and the vast majority of real Spring-based Java web apps in industry, Tomcat's servlet container capability is exactly what's needed, which is why it's the most widely used Java web container in the world.

![Web server versus application server: an application server is a superset](diagrams/web_vs_app_server.png)

> [!warning]
> A very common beginner confusion: "Is Tomcat a web server or an application server?" The honest answer is "neither, purely." Tomcat is a **servlet/JSP container**. It's often *called* a lightweight application server informally, but strictly speaking a full Java EE application server (like WildFly or WebLogic) offers a much larger set of enterprise services (distributed transactions, messaging, EJB) that plain Tomcat does not provide out of the box. In practice, most modern Java web apps (especially Spring-based ones) run happily on Tomcat because they don't need the extra heavyweight EJB/JMS machinery.

### 9.3 Examples in Practice

- **Apache Tomcat**: the most widely used servlet container; free, open source, lightweight; what we will use for Servlets and JSP later in this workshop.
- **JBoss / WildFly** (Red Hat): a full-fledged, open source Java EE application server.
- **GlassFish**: Oracle's (originally Sun's) reference implementation of the full Java EE specification.
- **WebLogic** (Oracle): a commercial, heavyweight application server widely used in large banks and enterprises in India for mission critical systems.
- **WebSphere** (IBM): another major commercial application server used in large enterprises.

---

## 10. Networking in Java: TCP/IP Socket Programming

Now we get to the part of Advanced Java that is closest to the metal: writing Java code that directly opens a network connection between two programs. Every web framework you will learn later, Servlets, Spring's embedded Tomcat, everything, is, underneath many layers of convenience, built on exactly the socket mechanism you're about to learn by hand.

### 10.1 What Is a Socket?

**Analogy first.** Think of an old-fashioned **telephone call**. To have a conversation, one person must be sitting by a phone that is *plugged in and ready to receive calls* (this is like a server "listening"). The other person *dials* that specific number (this is like a client "connecting"). Once the call connects, both sides can speak and listen continuously until either person hangs up. Crucially, the phone line remains a live, ongoing, two-way connection for the entire conversation. It isn't like sending one letter and waiting for a reply each time.

A **socket** in networking is exactly this: an endpoint for a live, two-way connection between two programs over a network, identified by an IP (Internet Protocol) address and a **port number** (think of the port number as an extension number within a large office phone system: the IP address gets you to the right building, the port number gets you to the right desk).

**TCP (Transmission Control Protocol)** is the underlying protocol that makes this "telephone call" style of communication reliable: it guarantees that data arrives completely, in the correct order, and re-sends anything lost along the way. This reliability comes at the cost of some extra overhead: TCP has to do more work (acknowledgements, retransmissions, ordering) than a "fire-and-forget" protocol would.

### 10.2 The TCP Client-Server Model in Java

Java's `java.net` package provides two central classes for TCP socket programming:

- `ServerSocket`: used by the *server* side. It doesn't represent a connection itself; it represents a program *waiting* at a specific port for incoming connection requests (like the phone sitting ready to ring). When a client connects, the `ServerSocket`'s `accept()` method returns a regular `Socket` object representing that specific conversation.
- `Socket`: used by *both* sides once a connection is established. It represents one live, two-way connection, and provides `getInputStream()` (to *read* data coming from the other side) and `getOutputStream()` (to *write* data to the other side).

![TCP client-server connection flow: bind, listen, accept, then a two-way stream](diagrams/tcp_socket_flow.png)

### 10.3 Complete Working Example: TCP Echo Server and Client

We will build a simple **echo server**: the server receives a line of text from the client and sends the exact same text back ("echoes" it): a minimal but complete, runnable example of a live two-way conversation over TCP.

**Server code:**

```java
// File: EchoServer.java
import java.io.*;
import java.net.*;

public class EchoServer {

    public static void main(String[] args) {
        int port = 5050; // The "extension number" clients must dial to reach us

        // Step 1: Create a ServerSocket that listens on the given port.
        try (ServerSocket serverSocket = new ServerSocket(port)) {
            System.out.println("Echo Server started. Waiting for a client on port " + port + " ...");

            // Step 2: Wait (block) here until a client connects.
            //         accept() returns a Socket representing THIS specific conversation.
            Socket clientSocket = serverSocket.accept();
            System.out.println("Client connected from: " + clientSocket.getInetAddress());

            // Step 3: Set up streams to read from and write to the client.
            BufferedReader in = new BufferedReader(
                    new InputStreamReader(clientSocket.getInputStream()));
            PrintWriter out = new PrintWriter(clientSocket.getOutputStream(), true);

            String line;
            // Step 4: Keep reading lines from the client until they send "exit" or disconnect.
            while ((line = in.readLine()) != null) {
                System.out.println("Received from client: " + line);

                if (line.equalsIgnoreCase("exit")) {
                    System.out.println("Client requested to close the connection.");
                    break;
                }

                // Step 5: Echo the same line back to the client.
                out.println("Echo: " + line);
            }

            // Step 6: Clean up.
            in.close();
            out.close();
            clientSocket.close();
            System.out.println("Connection closed. Server shutting down.");

        } catch (IOException e) {
            System.err.println("Server error: " + e.getMessage());
        }
    }
}
```

**Client code:**

```java
// File: EchoClient.java
import java.io.*;
import java.net.*;

public class EchoClient {

    public static void main(String[] args) {
        String serverAddress = "localhost"; // The server's IP address (same machine, for testing)
        int port = 5050;                    // Must match the server's port exactly

        // Step 1: Connect to the server. This is the "dialing the number" step.
        try (Socket socket = new Socket(serverAddress, port)) {
            System.out.println("Connected to Echo Server at " + serverAddress + ":" + port);

            // Step 2: Set up streams to write to and read from the server.
            PrintWriter out = new PrintWriter(socket.getOutputStream(), true);
            BufferedReader in = new BufferedReader(
                    new InputStreamReader(socket.getInputStream()));

            // Step 3: Set up a reader for the user's own keyboard input.
            BufferedReader keyboard = new BufferedReader(new InputStreamReader(System.in));

            String userInput;
            System.out.println("Type a message and press Enter (type 'exit' to quit):");

            // Step 4: Loop: read a line from the keyboard, send it to the server,
            //         then read and print the server's reply.
            while ((userInput = keyboard.readLine()) != null) {
                out.println(userInput);

                if (userInput.equalsIgnoreCase("exit")) {
                    break;
                }

                String response = in.readLine();
                System.out.println("Server replied: " + response);
            }

            // Step 5: Clean up.
            in.close();
            out.close();
            keyboard.close();
            System.out.println("Disconnected from server.");

        } catch (UnknownHostException e) {
            System.err.println("Could not find host: " + e.getMessage());
        } catch (IOException e) {
            System.err.println("Client error: " + e.getMessage());
        }
    }
}
```

#### Line-by-line explanation (Server)

- `import java.io.*;` and `import java.net.*;`: bring in the I/O classes (streams, readers, writers) and networking classes (`Socket`, `ServerSocket`) we need.
- `int port = 5050;`: we pick a port number for our server to listen on. Ports 0 to 1023 are reserved for well-known services (like port 80 for HTTP), so custom applications typically pick a number above 1024.
- `try (ServerSocket serverSocket = new ServerSocket(port))`: creates a `ServerSocket` bound to port 5050 on this machine. Using try-with-resources ensures the socket is automatically closed when we're done, even if an error occurs. If this line succeeds, our server is now actively "listening," like a phone plugged in and ready to ring.

> [!warning] Don't use port 5000 on a Mac
> On modern macOS (Monterey and later), port 5000 is silently occupied by the built-in AirPlay Receiver. If you try `new ServerSocket(5000)` it can fail with "Address already in use," or worse, a client can appear to "connect" to AirPlay's stub instead of your server and then hang forever waiting for a reply that never comes, with no clean error message. This is exactly the kind of thing that looks fine when you write it and then freezes live in front of a class. Always use a port like 5050 or 8081 for demos on macOS, and disable AirPlay Receiver (System Settings, then General, then AirDrop and Handoff) if you ever specifically need port 5000.
- `serverSocket.accept()`: this is a **blocking** call: the program pauses here, doing nothing, until a client actually connects. The moment a client connects, `accept()` returns a brand-new `Socket` object representing that specific, individual conversation (distinct from the `ServerSocket`, which just keeps listening for more connections in a real multi-client server).
- `clientSocket.getInetAddress()`: asks the socket which IP address the connected client is coming from, purely for our own logging and display.
- `new BufferedReader(new InputStreamReader(clientSocket.getInputStream()))`: `getInputStream()` gives us the raw byte stream coming *from* the client. We wrap it in an `InputStreamReader` (converts bytes to characters) and then a `BufferedReader` (lets us conveniently read whole lines with `readLine()`, and is more efficient than reading byte-by-byte).
- `new PrintWriter(clientSocket.getOutputStream(), true)`: `getOutputStream()` gives us the raw byte stream going *to* the client. `PrintWriter` lets us send text conveniently using `println()`. The second argument `true` enables **auto-flush**, meaning data is sent immediately after each `println()` instead of sitting in a buffer, essential for real-time back-and-forth communication.
- `while ((line = in.readLine()) != null)`: repeatedly waits for and reads one line of text sent by the client. `readLine()` also blocks until a full line arrives (or the connection closes, in which case it returns `null`).
- The `if (line.equalsIgnoreCase("exit"))` check lets the client politely signal it wants to end the conversation, so the server can `break` out of the loop.
- `out.println("Echo: " + line);`: sends the received text straight back to the client, prefixed with "Echo:", demonstrating the two-way nature of the socket.
- Finally, we `close()` the reader, writer, and socket to release the network resources cleanly, and print a shutdown message.

#### Line-by-line explanation (Client)

- `String serverAddress = "localhost";`: `"localhost"` means "this same computer." In a real deployment, this would be the server machine's actual IP address or domain name (e.g., `"192.168.1.10"` or `"portal.foodexpress.example"`).
- `new Socket(serverAddress, port)`: this is the "dialing" step: the client actively attempts to connect to the server listening at that address and port. If the server isn't running or isn't listening on that port, this line throws an exception (typically `ConnectException`).
- We set up `out` (a `PrintWriter` for sending text to the server) and `in` (a `BufferedReader` for receiving text from the server) exactly as the server did, but pointed at `socket`, the same underlying live connection, just from the client's end.
- `BufferedReader keyboard = new BufferedReader(new InputStreamReader(System.in));`: a *separate* reader, this time attached to `System.in` (the keyboard), so the user can type messages interactively.
- Inside the loop: we read one line the user typed, immediately send it to the server (`out.println(userInput)`), and if it wasn't `"exit"`, we then wait to read the server's echoed reply and print it to the console.
- The `catch (UnknownHostException e)` block specifically catches the case where the given hostname/IP simply cannot be resolved at all (different from the server just not listening).
- We close all three streams/readers and the socket cleanly at the end.

**How to run this example:** compile both files (`javac EchoServer.java EchoClient.java`), run `java EchoServer` in one terminal window, then run `java EchoClient` in a second terminal window (both on the same machine, since we used `"localhost"`). Type any message in the client terminal and watch the server log it and echo it back.

> [!warning]
> A very common beginner mistake: starting the client *before* the server is running and listening. Since `accept()` in the server must already be waiting for `new Socket(...)` in the client to succeed, running the client first will simply throw a connection-refused exception. Always start the server first.

> [!tip]
> This exact echo pattern (read a line, process it, write a response, repeat) is the literal foundation of how a web server processes an HTTP request. When you study Servlets in the next unit, remember that underneath all the convenience methods, a Servlet container is doing almost exactly this: accepting a socket connection, reading the incoming HTTP request text, and writing back an HTTP response as text.

---

## 11. Networking in Java: UDP Socket Programming

### 11.1 TCP vs UDP: Connection-Oriented vs Connectionless

**Analogy first.** We compared TCP to a telephone call: a continuous, monitored, two-way conversation where both sides confirm they can hear each other. Now think of **postcards** sent through ordinary postal mail. You write a postcard, drop it in a letterbox, and it's gone. You have no built-in guarantee it will arrive, no guarantee it will arrive *before* a postcard you send a minute later, and no ongoing "connection" to the recipient. But sending postcards is fast, requires no setup (no need to first "call" someone to check they're available), and is fine for many purposes where losing an occasional postcard, or them arriving out of order, isn't a disaster.

**UDP (User Datagram Protocol)** is the postcard model of networking. Unlike TCP:

- UDP is **connectionless**: there is no handshake or ongoing "session" between sender and receiver; each packet (called a **datagram**) is sent independently.
- UDP does **not guarantee delivery**: a datagram might simply be lost and neither side is automatically told.
- UDP does **not guarantee order**: datagrams can arrive in a different order than they were sent.
- In exchange, UDP is **faster and has less overhead**, because it skips all the bookkeeping (acknowledgements, retransmissions, ordering) that makes TCP reliable.

### 11.2 Java's UDP Classes

- `DatagramSocket`: represents an endpoint capable of sending and receiving UDP datagrams. Unlike `ServerSocket`/`Socket`, the *same* `DatagramSocket` class is used by both the "server" and "client" side, there is no separate "listening" class, because UDP has no persistent connection to accept.
- `DatagramPacket`: represents a single UDP packet: it bundles together the actual data (as a byte array) with the destination (or, on the receiving end, the source) IP address and port.

![UDP client and server exchanging independent datagrams, with no connection setup](diagrams/udp_socket_flow.png)

### 11.3 Complete Working Example: UDP Echo Server and Client

**Server code:**

```java
// File: UdpEchoServer.java
import java.net.*;

public class UdpEchoServer {

    public static void main(String[] args) {
        int port = 6000;
        byte[] receiveBuffer = new byte[1024]; // Space to hold an incoming datagram's data

        // Step 1: Create a DatagramSocket bound to our chosen port.
        try (DatagramSocket socket = new DatagramSocket(port)) {
            System.out.println("UDP Echo Server started on port " + port + " ...");

            while (true) {
                // Step 2: Prepare an empty packet to receive data into.
                DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);

                // Step 3: Wait (block) here until a datagram arrives.
                socket.receive(receivePacket);

                // Step 4: Extract the message text and the sender's address/port.
                String message = new String(receivePacket.getData(), 0, receivePacket.getLength());
                InetAddress clientAddress = receivePacket.getAddress();
                int clientPort = receivePacket.getPort();

                System.out.println("Received from " + clientAddress + ":" + clientPort + " -> " + message);

                if (message.equalsIgnoreCase("exit")) {
                    System.out.println("Exit signal received. Shutting down server.");
                    break;
                }

                // Step 5: Build a reply and send it back to the SAME address/port it came from.
                String reply = "Echo: " + message;
                byte[] replyData = reply.getBytes();
                DatagramPacket sendPacket =
                        new DatagramPacket(replyData, replyData.length, clientAddress, clientPort);
                socket.send(sendPacket);
            }

        } catch (Exception e) {
            System.err.println("Server error: " + e.getMessage());
        }
    }
}
```

**Client code:**

```java
// File: UdpEchoClient.java
import java.net.*;
import java.io.*;

public class UdpEchoClient {

    public static void main(String[] args) {
        String serverHost = "localhost";
        int serverPort = 6000;

        try (DatagramSocket socket = new DatagramSocket()) { // Step 1: any free local port
            InetAddress serverAddress = InetAddress.getByName(serverHost);
            BufferedReader keyboard = new BufferedReader(new InputStreamReader(System.in));

            System.out.println("Type a message and press Enter (type 'exit' to quit):");
            String userInput;

            while ((userInput = keyboard.readLine()) != null) {
                // Step 2: Package the message into a DatagramPacket addressed to the server.
                byte[] sendData = userInput.getBytes();
                DatagramPacket sendPacket =
                        new DatagramPacket(sendData, sendData.length, serverAddress, serverPort);
                socket.send(sendPacket);

                if (userInput.equalsIgnoreCase("exit")) {
                    break;
                }

                // Step 3: Wait for the server's reply datagram.
                byte[] receiveBuffer = new byte[1024];
                DatagramPacket receivePacket = new DatagramPacket(receiveBuffer, receiveBuffer.length);
                socket.receive(receivePacket);

                String reply = new String(receivePacket.getData(), 0, receivePacket.getLength());
                System.out.println("Server replied: " + reply);
            }

            keyboard.close();

        } catch (IOException e) {
            System.err.println("Client error: " + e.getMessage());
        }
    }
}
```

#### Line-by-line explanation (Server)

- `byte[] receiveBuffer = new byte[1024];`: UDP works with raw byte arrays, not character streams like TCP's readers/writers. We pre-allocate a 1024-byte buffer to hold whatever data arrives.
- `new DatagramSocket(port)`: creates a socket bound to port 6000 on this machine, ready to send and receive datagrams. Notice there is no `accept()` step and no persistent "connection": this single socket object handles every incoming datagram from any client, one at a time.
- Inside the `while (true)` loop, `new DatagramPacket(receiveBuffer, receiveBuffer.length)` creates an *empty* packet object whose only job right now is to describe "put up to 1024 bytes of incoming data here."
- `socket.receive(receivePacket);`: blocks until a datagram arrives from *any* client, then fills `receivePacket` with the data and automatically records the sender's address and port inside it.
- `new String(receivePacket.getData(), 0, receivePacket.getLength())`: converts the raw bytes back into a readable Java `String`. We must use `getLength()` (the actual number of bytes received) rather than the buffer's full size, since the buffer is often only partially filled.
- `receivePacket.getAddress()` and `receivePacket.getPort()`: UDP has no ongoing connection to "remember" the client, so we must extract exactly where this particular datagram came from, in order to know where to send our reply.
- The `if (message.equalsIgnoreCase("exit"))` check again lets us gracefully end the server loop.
- To reply, we build a new `DatagramPacket`, but this time using the constructor that also takes a destination `InetAddress` and port, explicitly targeting the client that just wrote to us, since (unlike TCP) there is no open "pipe" back to them.
- `socket.send(sendPacket);`: fires the reply off as an independent datagram; there's no confirmation it arrived.

#### Line-by-line explanation (Client)

- `new DatagramSocket()`: note, **no port number given**. This tells the OS (Operating System) to pick any available local port automatically, since as a client, we don't need a fixed, well-known port for others to find us at (we always initiate the conversation, so the server never needs to "look us up" independently).
- `InetAddress.getByName(serverHost)`: resolves `"localhost"` (or, in general, any hostname) into an actual `InetAddress` object. We cover this class properly in §12.
- For each line the user types, we convert it to bytes and wrap it in a `DatagramPacket`, this time using the constructor that specifies where to send it (`serverAddress`, `serverPort`) since UDP packets must always carry their destination: there's no persistent connection remembering it for us.
- `socket.send(sendPacket);` sends it off, exactly like the server's reply.
- If the message wasn't `"exit"`, the client then blocks on `socket.receive(receivePacket)` waiting for the server's reply datagram, and prints it once it arrives.

> [!warning]
> Notice how much more manual bookkeeping UDP code requires compared to TCP: with TCP, once a `Socket` is connected, both ends can simply use `in`/`out` streams and the OS handles routing every byte correctly. With UDP, *every single packet* must explicitly carry the destination address and port, because there is no persistent "pipe" remembering where to send things. This extra manual work is the direct cost of UDP's speed and lower overhead.

### 11.4 TCP vs UDP: When to Use Which

| Aspect | TCP | UDP |
|---|---|---|
| Connection | Connection-oriented (handshake first) | Connectionless (no handshake) |
| Reliability | Guaranteed delivery, automatic retransmission of lost data | No delivery guarantee, lost packets simply vanish |
| Ordering | Guaranteed: data arrives in the order it was sent | Not guaranteed: packets may arrive out of order |
| Speed / overhead | Slower, more overhead (acknowledgements, retransmissions) | Faster, minimal overhead |
| Java classes | `Socket`, `ServerSocket` | `DatagramSocket`, `DatagramPacket` |
| Real-world use cases | File transfer (FTP), banking transactions, web browsing (HTTP), email: anywhere losing/reordering data is unacceptable | Live video/audio streaming, online multiplayer gaming position updates, VoIP (Voice over IP) calls: anywhere a little data loss is tolerable but delay/lag is not |

![TCP versus UDP, side by side](diagrams/tcp_vs_udp_compare.png)

> [!example]
> When you do an online bank transfer, the system *must* use a TCP-based protocol. Losing even one byte of "which account, how much money" data, or having two instructions arrive in the wrong order, could be a disaster. But when you're watching a live cricket match streamed online, if one tiny video frame is lost, the stream just skips ahead slightly. Nobody wants the player to "wait and resend" that one lost frame and introduce lag, so streaming protocols favour UDP's speed over TCP's guarantees. Similarly, in an online multiplayer game, if one position-update packet for another player is lost, the *next* update (arriving a fraction of a second later) makes it irrelevant anyway, so game engines often prefer UDP to avoid the lag TCP's reliability guarantees would introduce.

---

## 12. The URL and InetAddress Classes

Raw sockets (§10, §11) are the foundation, but Java also provides higher-level, more convenient classes for two extremely common networking tasks: working with web addresses, and looking up machine addresses. Both live in the `java.net` package alongside `Socket` and `DatagramSocket`.

### 12.1 The `URL` Class

**Analogy first.** A URL (Uniform Resource Locator) is like a full postal address written in a very specific, structured format: house number, street, area, city, PIN code: each part means something specific and in a fixed position. `https://www.foodexpress.example/admissions?year=2026` similarly breaks down into meaningful parts: the *protocol* (`https`), the *host* (`www.foodexpress.example`), the *path* (`/admissions`), and *query parameters* (`year=2026`). Java's `URL` class understands this structure and can also *fetch* the content at that address for you.

![Anatomy of a URL: protocol, host, port, path, and query string](diagrams/url_anatomy.png)

```java
// File: UrlContentReader.java
import java.io.*;
import java.net.*;

public class UrlContentReader {

    public static void main(String[] args) {
        try {
            // Step 1: Create a URL object representing the web address.
            URL url = new URL("https://example.com");

            // Step 2: Inspect the individual parts of the URL.
            System.out.println("Protocol : " + url.getProtocol());
            System.out.println("Host     : " + url.getHost());
            System.out.println("Path     : " + (url.getPath().isEmpty() ? "/" : url.getPath()));
            System.out.println("Port     : " + (url.getPort() == -1 ? "default" : url.getPort()));

            // Step 3: Open a connection to that URL and read its content.
            URLConnection connection = url.openConnection();
            BufferedReader reader = new BufferedReader(
                    new InputStreamReader(connection.getInputStream()));

            String line;
            int linesToShow = 5; // Just print the first few lines for demonstration.
            System.out.println("\n--- First few lines of the page content ---");
            while ((line = reader.readLine()) != null && linesToShow > 0) {
                System.out.println(line);
                linesToShow--;
            }

            reader.close();

        } catch (MalformedURLException e) {
            System.err.println("The URL is not formatted correctly: " + e.getMessage());
        } catch (IOException e) {
            System.err.println("Could not read from the URL: " + e.getMessage());
        }
    }
}
```

#### Line-by-line explanation

- `URL url = new URL("https://example.com");`: parses the given text into a structured `URL` object. If the text isn't a validly formatted URL at all, this throws `MalformedURLException` immediately, before we even try to contact anything over the network.
- `url.getProtocol()`, `url.getHost()`, `url.getPath()`, `url.getPort()`: these methods simply read back the individual parts the `URL` object already parsed out of the string, with no network activity involved yet. `getPort()` returns `-1` if no port was explicitly specified in the URL (meaning "use the protocol's default," e.g., 443 for HTTPS). Note `getPath()` returns an **empty string**, not `"/"`, for a bare domain like `https://example.com` with nothing after it. We print `/` ourselves in that case purely for a clearer display; the empty string is technically correct.
- `url.openConnection()`: this is where actual networking begins: it returns a `URLConnection` object representing a not-yet-opened connection to that address.
- `connection.getInputStream()`: actually opens the connection and gives us a byte stream of the response content, exactly analogous to `socket.getInputStream()` in our raw TCP example, because under the hood, `URLConnection` for an HTTP(S) URL is doing precisely the socket + HTTP request/response work we did manually in §10, just wrapped in a much more convenient API.
- We wrap that in a `BufferedReader` exactly as before, and print the first five lines of the page's raw content as a demonstration, then close the reader.

> [!tip]
> Compare this `URL`/`URLConnection` example carefully with the raw TCP `EchoClient` from §10. Notice the *shape* of the code is nearly identical: connect, get an input stream, read lines. This is because `URL`/`URLConnection` is essentially a convenience wrapper that does the socket connection and raw HTTP request-writing *for you*. Seeing both side by side is meant to make that connection click.

### 12.2 The `InetAddress` Class

**Analogy first.** When you tell a taxi driver "take me to Infosys Campus, Pune," the driver's GPS (Global Positioning System) app translates that human-friendly name into precise GPS coordinates before it can actually navigate there. Similarly, humans refer to computers by easy-to-remember **hostnames** (like `www.google.com` or `portal.foodexpress.example`), but computers actually need the numeric **IP address** to route traffic. The **DNS (Domain Name System)** is the internet's "GPS lookup service" that performs this translation, and Java's `InetAddress` class is how your program talks to that service.

```java
// File: InetAddressDemo.java
import java.net.*;

public class InetAddressDemo {

    public static void main(String[] args) {
        try {
            // Step 1: Look up a single IP address for a given hostname.
            InetAddress address = InetAddress.getByName("www.google.com");
            System.out.println("Hostname     : " + address.getHostName());
            System.out.println("IP Address   : " + address.getHostAddress());

            // Step 2: A hostname can map to MULTIPLE IP addresses (common for big sites).
            //         getAllByName() returns all of them.
            InetAddress[] allAddresses = InetAddress.getAllByName("www.google.com");
            System.out.println("\nAll IP addresses for www.google.com:");
            for (InetAddress addr : allAddresses) {
                System.out.println(" - " + addr.getHostAddress());
            }

            // Step 3: Find out our OWN machine's address (reverse-style lookup).
            InetAddress localHost = InetAddress.getLocalHost();
            System.out.println("\nLocal machine hostname : " + localHost.getHostName());
            System.out.println("Local machine IP       : " + localHost.getHostAddress());

        } catch (UnknownHostException e) {
            System.err.println("Could not resolve hostname: " + e.getMessage());
        }
    }
}
```

#### Line-by-line explanation

- `InetAddress.getByName("www.google.com")`: sends a DNS lookup request asking "what IP address does this hostname correspond to?" and returns *one* `InetAddress` object representing the answer. This throws `UnknownHostException` if the hostname simply doesn't exist or cannot currently be resolved (e.g., no internet connection).
- `address.getHostName()` and `address.getHostAddress()`: the first gives back the human-readable hostname (as we passed in, or as resolved), the second gives the actual numeric IP address (e.g., `142.250.183.68`), exactly the two "GPS translation" ends of our analogy.
- `InetAddress.getAllByName("www.google.com")`: large websites are often served from *many* physical servers for load-balancing and reliability, so a single hostname can legitimately map to several different IP addresses. This method returns *all* of them as an array, rather than just picking one.
- `InetAddress.getLocalHost()`: instead of looking up a remote hostname, this asks "what is *this* machine's own hostname and IP address?" This is useful for logging or for a server announcing its own address.
- The single `catch (UnknownHostException e)` handles lookup failures for any of the three calls above, since all can throw it.

> [!note]
> `InetAddress` and `URL` are the two classes you will reach for constantly whenever Advanced Java code needs to talk to another machine by name rather than by writing out raw socket code, but as you've now seen firsthand in Section 10 through Section 12, all of them ultimately rely on the same underlying TCP/IP and DNS mechanisms we explored by hand.

---

## Key Terms Glossary

- **Advanced Java / Java EE / J2EE / Jakarta EE**: the enterprise extension of Core Java, providing APIs for web, networking, database, and distributed-system development.
- **API (Application Programming Interface)**: a set of pre-built classes/methods you can call instead of writing everything from scratch.
- **Application Server**: server software that runs the full Java EE stack (Servlets, EJB, JMS, transactions), e.g., WildFly, GlassFish, WebLogic.
- **Bytecode**: the platform-neutral, compiled form of Java code (`.class` files) that the JVM executes.
- **Client**: the program that initiates a network request (e.g., a browser).
- **DatagramPacket**: a Java class representing a single UDP data packet, including its data and destination/source address.
- **DatagramSocket**: a Java class for sending and receiving UDP datagrams.
- **DNS (Domain Name System)**: the internet's system for translating human-readable hostnames into numeric IP addresses.
- **Enterprise Application**: an application built to handle scale, multi-user access, security, transactions, and integration with other systems.
- **GUI (Graphical User Interface)**: a visual interface a user interacts with.
- **HTTP (HyperText Transfer Protocol)**: the protocol governing request/response communication between web clients and servers.
- **HTTP Headers**: key-value metadata attached to an HTTP request or response, separate from the main content.
- **HTTP Method**: the verb in an HTTP request describing the intended action (GET, POST, PUT, PATCH, DELETE, HEAD).
- **HTTP Status Code**: a three-digit code in an HTTP response indicating the outcome (e.g., 200 OK, 404 Not Found).
- **InetAddress**: a Java class representing an IP address, used for DNS lookups.
- **IP Address (Internet Protocol Address)**: a numeric address identifying a machine on a network.
- **IRCTC (Indian Railway Catering and Tourism Corporation)**: example of a large-scale Indian enterprise web application.
- **JDBC (Java Database Connectivity)**: the Java API for connecting to and querying relational databases.
- **JDK (Java Development Kit)**: JRE plus development tools (compiler, debugger) needed to write and build Java programs.
- **JRE (Java Runtime Environment)**: JVM plus core libraries needed to run (but not compile) Java programs.
- **JVM (Java Virtual Machine)**: the engine that executes Java bytecode, translating it to machine-specific instructions.
- **n-tier Architecture**: an application design splitting responsibilities across layers (commonly presentation, business/logic, and data tiers).
- **Port Number**: a number identifying a specific application/service on a machine, alongside its IP address.
- **Presentation Tier**: the layer of an n-tier application the user directly sees/interacts with.
- **Business/Logic Tier**: the layer of an n-tier application containing decision-making rules.
- **Data Tier**: the layer of an n-tier application responsible for permanent data storage.
- **Servlet**: a Java class that runs inside a web/servlet container to handle HTTP requests and generate dynamic responses (studied in depth in Unit 2).
- **ServerSocket**: a Java class representing a TCP server endpoint that listens for and accepts incoming client connections.
- **Socket**: an endpoint of a live two-way network connection, identified by IP address and port.
- **Static vs Dynamic Content**: fixed, unchanging content versus content generated on the fly per request.
- **TCP (Transmission Control Protocol)**: a connection-oriented, reliable transport protocol guaranteeing ordered, complete delivery.
- **Transaction**: a set of operations guaranteed to either all succeed or all fail together, preserving data consistency.
- **UDP (User Datagram Protocol)**: a connectionless, unreliable-but-fast transport protocol with no delivery or ordering guarantees.
- **URL (Uniform Resource Locator)**: a structured web address specifying protocol, host, path, and other components.
- **Web Application**: software accessed by users over a network via a browser, with logic and data residing on a server.
- **Web Container / Servlet Container**: software (e.g., Tomcat) that manages the network/HTTP plumbing so Servlets can focus on business logic.
- **Web Server**: server software focused on serving static content and basic HTTP handling (e.g., Apache HTTP Server, Nginx).
- **WORA (Write Once, Run Anywhere)**: Java's principle that compiled bytecode runs unmodified on any platform with a compatible JVM.

---

## Summary

- **Advanced Java (Java EE / Jakarta EE)** builds on Core Java to support large, multi-user, networked, transactional, web-facing systems. It's a toolkit for scale and coordination, not a "harder" version of the language.
- **OOP concepts** (encapsulation, inheritance, polymorphism, interfaces) don't disappear in enterprise Java. They become *more* important, enabling safe collaboration across large teams and flexible, swappable system components.
- Advanced Java powers real systems you use daily: banking, e-commerce, government/citizen portals like IRCTC, college ERPs, and insurance/telecom billing.
- **JVM, JRE, and JDK** are nested layers: JVM executes bytecode, JRE = JVM + libraries (run programs), JDK = JRE + dev tools (build programs), together enabling "write once, run anywhere."
- An application becomes **enterprise-grade** when it must handle scale, concurrent multi-user access, security, transactions, integration, and reliability.
- **n-tier architecture** separates presentation, business/logic, and data concerns so each can change, scale, and be secured independently, illustrated cleanly by a food-delivery app's screen, rules engine, and database.
- **HTTP** governs the request-response cycle underlying the entire web: methods (GET/POST/etc.) declare intent, status codes report outcomes, and headers carry metadata alongside the actual content.
- A **web application** serves dynamic, server-generated content to clients over a network; a **web/servlet container** (e.g., Tomcat) handles the HTTP plumbing so business logic (Servlets) can focus purely on generating responses; **application servers** (WildFly, GlassFish, WebLogic) add the full Java EE feature set on top.
- **TCP sockets** (`Socket`, `ServerSocket`) provide reliable, ordered, connection-oriented communication, like a telephone call, and are the literal foundation underneath HTTP and every web framework.
- **UDP sockets** (`DatagramSocket`, `DatagramPacket`) provide fast, connectionless, best-effort communication, like sending postcards, ideal where speed matters more than guaranteed delivery (streaming, gaming, VoIP).
- The `URL` class provides a convenient, structured way to represent and fetch web content, while `InetAddress` provides DNS lookup capability to translate hostnames into IP addresses. Both are convenience layers built on the same socket/TCP-IP foundations covered earlier in the unit.

---

## Self-Check Questions

1. In your own words, explain the difference between Core Java and Advanced Java. Why can't Core Java alone build a system like a college admission portal?
2. Pick one OOP pillar (encapsulation, inheritance, polymorphism, or interfaces) and explain, with an example different from the ones in these notes, why it becomes more important as a system grows to enterprise scale.
3. Draw (or describe in words) the relationship between the JDK, JRE, and JVM. Which one would you need if you only wanted to *run* someone else's compiled Java program without modifying it?
4. Explain "write once, run anywhere" and describe the specific role bytecode and the JVM each play in making it possible.
5. List the six properties that typically make an application "enterprise-grade." Pick any two and explain, using a real or hypothetical example, why a system lacking that property would fail in practice.
6. Using the online food ordering example (or a different app of your choice), identify what belongs in the presentation tier, business/logic tier, and data tier.
7. Walk through the HTTP request-response cycle step by step for a student checking their exam result online. Where does the request happen, where does the response happen, and what might the status code be if the result isn't published yet?
8. Explain the difference between a web server and an application server. Where does Tomcat fit, and why is this a slightly tricky classification question?
9. In the TCP echo server/client example, explain what would happen (and why) if you tried to start the client before starting the server.
10. A company is deciding whether to use TCP or UDP for two features: (a) uploading exam answer-sheet PDFs, and (b) showing a live "X students online now" counter that updates every second. Recommend a protocol for each and justify your answer using the properties of TCP and UDP covered in this unit.
