# Advanced Java: Self-Paced Track

A free, self-paced course covering the foundational two modules of Advanced Java (Java EE / Jakarta EE): the platform fundamentals, networking, and the servlet model that every later Java web technology (JSP, Spring MVC, REST APIs) is built on top of.

Prepared by **Prof. Tushar Mahore**. Syllabus reference: MIT ADT University, School of Engineering and Sciences (SOES).

---

## Who this is for

Anyone who already knows Core Java (classes, objects, inheritance, exceptions, collections) and wants to learn how Java is used to build real, networked, multi-user, web-facing systems, at their own pace, with no live class required.

## How this course works

1. Read a module's `README.md` top to bottom. Every concept includes a real-world analogy, a diagram, complete working code with a line-by-line explanation, and a short self-check at the end of the module itself.
2. Once a module feels solid, complete its assignment (10 questions, easy to moderate difficulty, every answer traceable directly back to that module's notes).
3. Move to the next module.

There are no automated checks in this repository. This is reading-and-practice material, not a graded platform, use the self-check questions inside each module and the assignment questions to test yourself honestly before moving on.

## Course outline

| # | Module | You will learn | Assignment |
|---|---|---|---|
| 1 | [Introduction to Advanced Java, Networking & Web Fundamentals](modules/01-introduction/README.md) | Core Java vs Java EE, JVM/JRE/JDK, enterprise application concepts, n-tier architecture, HTTP fundamentals, web containers, TCP and UDP socket programming, URL and InetAddress | [10 questions](assignments/01-introduction.md) |
| 2 | [Servlets](modules/02-servlets/README.md) | The servlet life cycle and thread safety, HTTP methods and the deployment descriptor, ServletContext vs ServletConfig, attributes and RequestDispatcher, the Filter API, cookies and HttpSession, session tracking techniques | [10 questions](assignments/02-servlets.md) |

Every diagram in both modules is an original, generated illustration (Graphviz), not sourced from any third party. Every code example has been written to be compiled and run for real, not just described.

## Prerequisites

- Core Java: classes, objects, inheritance, interfaces, exceptions, collections (`ArrayList`, `HashMap`), basic I/O.
- No prior web development or networking experience is assumed. Module 1 builds HTTP and sockets up from first principles.

## License

Course content is provided under the MIT License (see [`LICENSE`](LICENSE)), you're free to use, adapt, and share it.
