## Requirements
- Node.js (version 0.10.5+)
- Node Package Manager (version 1.4.9+, typically comes with Node)
## Verify requirements
```
node --verison
npm --version
```
## Inital setup
### Global packages
```
npm install -g bower
```
### Clone project repository and checkout empty project
**step-0** 
```
git clone https://github.com/sheenathejunglegirl/wwc-attendee.git
cd wwc-attendee.git

git checkout step-0
```

### Verify checkout
```
python -m SimpleHTTPServer
```
Open browser to <http://localhost:8000> and you should see "Welcome to Polymer"