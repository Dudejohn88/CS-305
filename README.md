# CS-305
Software Security

Briefly summarize your client, Artemis Financial, and its software requirements. Who was the client? What issue did the company want you to address?
Artemis Financial is a consulting company that develops individualized financial plans for its customers. The company wanted to modernize its public web interface and add a file verification step so that data transferred through the application could be checked for integrity. They also wanted the communication to be secured with HTTPS.

What did you do well when you found your client’s software security vulnerabilities? Why is it important to code securely? What value does software security add to a company’s overall well-being?
I correctly identified that the application needed both a checksum for data integrity and encrypted transport. Coding securely matters because financial data is sensitive. A breach can expose customer information, damage trust, and create legal risk. Strong security protects the company’s reputation and reduces the chance of costly incidents.

Which part of the vulnerability assessment was challenging or helpful to you?
Generating the self-signed certificate and configuring the keystore in the properties file took the most trial and error. Once it was working, the dependency-check report was helpful because it confirmed the changes did not introduce new known issues in the libraries.

How did you increase layers of security? In the future, what would you use to assess vulnerabilities and decide which mitigation techniques to use?
I added a SHA-256 checksum endpoint so the application can verify that data has not been altered, and I switched the server to HTTPS using a self-signed certificate. In the future I would continue to use dependency-check for library vulnerabilities and manual code review for logic issues, then match mitigations to the specific risk.

How did you make certain the code and software application were functional and secure? After refactoring the code, how did you check to see whether you introduced new vulnerabilities?
I ran the application and confirmed the /hash endpoint returned the expected checksum over HTTPS. After the changes I ran the dependency-check Maven plugin again and reviewed the report to verify no new vulnerabilities had been introduced by the refactoring.

What resources, tools, or coding practices did you use that might be helpful in future assignments or tasks?
The Java keytool for certificate generation, the OWASP dependency-check Maven plugin for static analysis, and the MessageDigest class for SHA-256 were all practical. Using a clear process for reviewing the vulnerability assessment flow diagram also helped keep the work focused on the right security areas.

Employers sometimes ask for examples of work that you have successfully completed to show your skills, knowledge, and experience. What might you show future employers from this assignment?
I would show the Practices for Secure Software Report and the refactored code. Together they demonstrate that I can add cryptographic verification and HTTPS to an existing application, run static testing, and document the security decisions.
