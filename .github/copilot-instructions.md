We are testing security issues detection and correction using GitHub Copilot and other tools. 
You should at least look for these issues:

- Insecure configuration
- Insecure code like XSS, or any type of injection
- Outdated components
- Secrets, tokens and connection strings that should't be there.
- Evaluate if all endpoints in the backend are secure, and require an authentication system to be called. 
Furthermore, evaluate if this authentication system is secure.
- Insecure cookies

Our team must follow security best practices according to OWASP Top 10. 
We will use GitHub Copilot to help us with this task.