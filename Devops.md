WATERFALL- OUTDATED TRADITIONAL SOFTWARE DEVELOPMENT LIFE CYCLE (SDLC) DOESNT SUPPORT RAPID DEVELOPMENT
AGILE SOFTWARE DEVELOPMENT CYCLE - SPEED UP DELIVERY RATE OF PRODUCTS, FLEXIBILITY

3 MAJOR PARTS OF APPLICATION LIFECYCLE
DEVELOPMENT
TESTING
OPERATION

DEVOPS BRINGS 3 MAJOR PARTS TOGETHER
- ONE TEAM PERFORMS ALL THE FUNCTIONS

SECURITY IN DEVOPS
TWO IMPORTANT QUESTIONS TO THINK ABOUT
1. HOW DO YOU PERFORM ALL OF YOUR TESTING QUICKLY?
2. WHO IS THE RESPONSIBLE FOR THE SECURITY IN THE DEVOPS CULTURE?

DevSecOps
* Merging of security into DevOps process
* Further the goal of giving dev teams more ownership
* Integrated automated security into every step of the process


DEVSECOPS:AUTOMATION
- Key to being quick and agile\
- May affect which tools will be used
- Everything needs to happen quicky

* Put something of the script that run in the background and push meaningful results to your developers
* Real-time notifications for the developers like Jira
* Immediate notification mechanisms like  ChatOps, slack or hipchat

DEVSECOPS:EDUCATION
- Educate the developers on security basics
- Ensure they have the tools and resources to fix security issues
- Key is to empower the developer to own security

MOVE SECURITY TO THE LEFT
CODE REVIEW ARCHITECTURAL REVIEW <----- STATIC/DYNAMIC SCAN INTERACTIVE SCAN <------ VULNERABILITY SCAN

SECURITY IN DEVOPS
Security needs to provide:
1. Framework - what test need to be run such static, dynamic or interactive?
2. Tools
3. Expertise

Security team and dev team are partners.
DEV TEAM are RESPONSIBLE, SECURITY TEAM are ACCOUNTABLE

DEVOPS AND THE CLOUD
* Advantages of both are the same 

WHAT IS API
* APPLICATION PROGRAMMING INTERFACE
* Allow you to remotely connect to application via command line
* Can get data, send data, or start a process remotely

WHAT DO API's MEAN TO DEVSECOPS?
API ENABLE:
* Remote scanner
* Connectivity to testing systems and defect tracking 

API's: Key to DevSecOps Automation
* Takes the manual part out of the equation
* Allows for scripting
* Allows easy flexibility and testing

Type of Tools
Static Application Security Testing (SAST)
- Analyze source code
- Support multiple languages
Commercial: Fortify, Veracode, Checkmarx
OpenSource: Find Security Bugs, Brakeman, BMD

Dynamic Application Security Testing (DAST)
- Runs automated penetration scans
- Tries to hack into the website
- Scan takes a long time to complete
Commercial: Invicti, Burp, Acunetix
OpenSource: ZAP

Interactive Application Security Testing (IAST)
- Security tests happen while app is used
- Works using Instrumentation
- Low false positive rate and immediate feedback
* Perfect for DevOps security testing
Commercial: Contrast, Seeker, Hdiv

The key to DevSecOps is continuous

Continuous DevOps
* Goals for DevOps are speed and constant feedback
* Continuous Integration
* Continuous Delivery 

Continuous Integration/Continuous Deployment (CI/CD)
CI: Continuous Integration
- Check codes in several times a day
- Lots of built-in automation
- Leads to earlier and quicker detection of issues 
- Automated developer check-in
- After check-in, code is integrated
- Automated tests completed next

CD: Continuous Delivery
- Follows Continuous Integration
- Automated release process
- Release time can be custom but automated 

CD: Continuous Deployment
- Next level CI/CD
- Next steps after CI passes checks
- Automated release to production
- Usually goes together with CI
- Takes your process from weeks down to minutes


CI/CD Advantages
* Very fast
* Very agile
* Lower costs
* Short feedback time

CI/CD Challenges
* Very fast
* Different mindset
* Typical security process doesn't work

Container and DevOps
Container in AppDev - Package software into standard units to allow for easy deployment

Infrastructure as Code (IaC)
- Managing and provisioning of infrastructure through code
- Get rid of manual deployment of Infrastructure
- Treated like source code

Important of IaC
1. Speed
2. Consistency
3. Makes development more reliable

Securing IaC
1. Scan for vulnerability before check-in
2. Break the build
3. Part of a good shift-left strategy

Security as Code
GUI-less DevOps
* Goal is no GUI interaction
* Use API's or Automation
* Build security into the pipeline
- Add any security checks that are possible into code
- Supplement standard tests like static and dynamic
- Work over time to move any manual steps to code

Application Security in DevSecOps
1. Integrated - Works with the development process
2. Quick - Rules are set up to pass or fail, so the results are returned quicky
3. Repeatable - Testing can be happen once a day or once a month

Ops and Dev
Ops is as important as Dev
* Easy to focus on application security
* Good DevOps includes infrastructure automation
* DevSecOps should include Ops check

Automation on the Ops side
- Vulnerability scanning
- Network security group review
- Automated patching compliance
- Encryption at rest

Unified Tools
Tools should be part of a single pipeline:
Dev: Detect
Ops: Detect, Protect and Block

OPENSOURCE FOR DEVSECOPS TOOLS
1. FIND SECURITY BUGS
2. OWASP ZAP
3. SQLMAP
4. OVENVAS

RESOURCE FOR DEVSECOPS
1. DEVSECOPS CHECKLIST - GITHUB
2. DESCEOPS REFERENCE DESIGN
3. AWESOME-DEVSECOPS - GITHUB






