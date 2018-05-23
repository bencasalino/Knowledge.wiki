
osting/Development
Define: 
DNS
FTP
HTTP
SSL?
etc.
TTL: 
C NAME 
A RECORD 


QA: 
Mobile Device testing: mobiletest.me 
Proxy server: kproxy.com
Propagation status: https://www.whatsmydns.net/ (CNAME and A Records)  
Heroku
Resource: https://scotch.io/tutorials/how-to-deploy-a-node-js-app-to-heroku 
Heroku Deployment
CLI: heroku create (name optional)
Name can be changed on Heroku website
Project must contain .gitignore file (gitignore node)
CLI: git remote -v
Should be showing the respective heroku & github remotes (4 total) 
CLI: git add .
CLI: git commit -m " initial upload to heroku"
CLI: git push heroku master
CLI: heroku open
Can be checked at the heroku URL or via postman   
Firebase
Firebase Deployment
Create project on Firebase website. 
CLI: firebase init
Select "Hosting" (using spacebar to fill circle) 
Select the project that is to be hosted. 
Use . for the public directory (so all files in the folder are included) 
Answer for overwrite index: No - and - overwrite app: No
CLI: firebase deploy

DNS/NameCheap
Firebase/NameCheap Hosting
Follow Firebase and/or Heroku Deployment Steps
Make sure repo has a CNAME file. 
On the Firebase website console navigate to the "Hosting" tab
Select "Add Domain" 
Under add domain input the url without http://www  test.com
Verify the domain by adding the TXT file on Namecheap 
Add the Firebase IP address as A Records on Namecheap

Firebase Console/Project Hosting Settings
Domain
Status
ben-casalino.firebaseapp.com


bencasalino.com
Connected
www.bencasalino.com
→  bencasalino.com
Connected

NameCheap Advanced DNS Record Settings 
Type
Host
Value
TTL
A Record
@
151.101.1.195 ← Firebase’s IP
Automatic
A Record
@
151.101.65.195 ← Firebase’s IP
Automatic
TXT Record
@
google-site-verification="key"
Automatic
URL Redirect Record
www
http://bencasalino.com/
Unmasked



