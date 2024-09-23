**Application Vulnerabilities and Attacks**
- Application attacks look for bulnerabilities in the application to manipulate the application in order to compromise it
- Application attacks frequency to result in privilege escalation, which allows the attacker to gain illicit access to elevated righs or priveleges beyond what is entitled for a user.

**Application Attacks**

- A common type of attack is an application attack directed at programs running on Internet web servers, known as web-based attacks
- A web server provides services that are implemented as 'web applications' thorough software applications running on the server
- Web-based attacks frequently result in directory traversal
  * This type of attack takes advantage of a vulnerability so that a user can move from the root directory to other restricted directories.

* In a cross-site scripting (XSS) attack, a website that accepts user input without validting it and uses that input in a repsonse can be exploited

* An attacker can take advantage in an XSS attack by tricking a valid website into feeding a malicious script to a nother user's web browser
* One of the most common injection attacks (SQL injection) insters statements to manipulate a database server
  * SQL stands for Structured Query Language
* By entering crafted SQL statements as user input, information from the database can be extracted or the existing can be manipulated

**Protecting Endpoints**

- Protection on computer end point can be accomplished through software installed on the end point, such as the following:
  * Antivirus, web browser protections, and monitoring and response systems.
- Antivirus (AV) software can examine a computer for file-based virus infections and monitor computer activity and scan new documents that might contain a virus
  * Log files created by AV products can provide info regarding attacks
  * Older AV products user signature-based monitoring, called static analysis
  * A newer approach to AV is heuristic monitoring, called dynamic analysis.
Web browsers offer the following security on endpoint computers
- Secure cookies are sent to a web server with an encrypted request over the secure HTTPS protocol
  * This prevents an unauthorized person from intercepting a cookie that is being transmitted between the browser and web server
- HTTP Response headers are headers that tell the browser how to behave while communicating with the website.
There are three types of monitoring and response systems for endpoint computers
- Host Intrustion Detection systems - Is a software-based application that runs on an endpoint computer and can detect an attack has occurred 
- Host Intrusion prevention systems monitor endpoint activity to immediately block a malicious attack by following specific rules
- Endpoint detection and response tools are considered more robust than HIDS and HIPS.

Endpoint detection and response (EDR) tools can aggregate data from multiple endpoint computers to a centralized database so that security professional can further investigate and gain a better picture of events
- EDR tools can perform more sophisticated analytics that identify patterns an detect anomalies
  * This can help detect unusual or unrecognized activities by performing baseline comparisons of normal behaviour.

**Hardening Endpoints**

Hardening endpoints involved patch management and OS protections

- Effective patch management involves two types of patch management tools to administer patches
  * Patch distribution using automated management tools
  * Patch reception in Microsoft Windows 11 can be delayed from one to five weeks
     * After that updates will resume
     * Users can set a time range when the computer will restart after an update has been installed.
- Protections at the OS level include the following:
  * Disabaling unnecessary ports and protocols
  * Application allow list - a list of approved applications to run the OS so that any item not approved will not function
  * Sandbox - a "container" in which an application can be run so that it does not impact the underlying OS