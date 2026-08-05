# Assignment 2: Servlets

Covers [Module 2](../modules/02-servlets/README.md). All 10 questions are easy to moderate difficulty; every answer can be found directly in the module notes.

---

1. **(Easy)** Define a servlet, and name the class most servlets extend in order to get automatic HTTP-method routing.

2. **(Easy)** List the three servlet life cycle methods, and state how many times each one is called during a servlet's entire lifetime.

3. **(Moderate)** Explain why storing per-user data in a servlet's instance variable is unsafe, and state what should be used instead.

4. **(Easy)** List any four HTTP methods and their corresponding servlet methods (e.g. GET maps to doGet()).

5. **(Moderate)** Differentiate between `ServletContext` and `ServletConfig` with respect to their scope and how each one is obtained in code.

6. **(Moderate)** Explain the difference between `RequestDispatcher.forward()` and `response.sendRedirect()`, and state one situation where each should be used.

7. **(Easy)** State the purpose of a `Filter`, and name its three life cycle methods.

8. **(Moderate)** Explain why HTTP is stateless, and describe how cookies help a web application maintain state across multiple requests.

9. **(Easy)** List the four session tracking techniques supported by the Servlet API.

10. **(Moderate)** A developer writes `session.setMaxInactiveInterval(30)`, expecting a 30-minute session timeout. Explain what actually happens, and why.
