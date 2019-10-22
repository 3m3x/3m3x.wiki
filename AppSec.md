[OWASP Mobile Application Security Verification Standard](https://github.com/OWASP/owasp-masvs)

# Learn
* Learning Go for security practitioners
  * http://securitygobyexample.com/
  * https://github.com/parsiya/Hacking-with-Go/
* [PyT slides](https://docs.google.com/presentation/d/1JfAykAxR0DcJwwGfHmhrz1RhhKqYsnt5x_GY8CbTp7s) how PyT works (control-flow analysis, data-flow analysis, etc). automating what you'd do manually as a whitebox appsec tester
## Security Development Lifecycle (SDL)
* https://slack.engineering/moving-fast-and-securing-things-540e6c5ae58a
* [DevSecOps: What, Why and How](https://i.blackhat.com/asia-19/Thu-March-28/bh-asia-Shrivastava-DevSecOps.pdf) BH Asia 2019
## Pushing Left
* An example of _really_ pushing left by refactoring a shitty cumbersome workflow and creating a smoother pentest UX https://segment.com/blog/hacking-with-a-heads-up-display/

# Libraries
* [SSRF Protection Library for PHP - http://safecurl.fin1te.net](https://github.com/wkcaj/safecurl)
* [An SSRF-preventing wrapper around Python's requests library](https://github.com/JordanMilne/Advocate)

# Tools
* https://github.com/coreos/clair Vulnerability Static Analysis for Containers
* https://github.com/sobolevn/git-secret a bash tool which stores private data inside a git repo
* https://github.com/PyCQA/bandit pluggable, static analysis tool for detecting unsafe Python code (pretty decent!)
* https://github.com/uber/focuson A tool to surface security issues in python code
* https://github.com/Yelp/detect-secrets
* https://github.com/python-security/pyt A Static Analysis Tool for Detecting Security Vulnerabilities in Python Web Applications
* https://github.com/mre/awesome-static-analysis **Static analysis tools for all programming languages**

# Encryption
* https://pythonhosted.org/itsdangerous/
  * Internally itsdangerous uses HMAC and SHA1 for signing by default and bases the implementation on the Django signing module. It also however supports JSON Web Signatures (JWS).