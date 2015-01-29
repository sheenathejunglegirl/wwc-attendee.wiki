## Requirements
- Node.js (version 0.10.5+)
- Node Package Manager (version 1.4.9+, typically comes with Node)
## Verify requirements
```
$ node --verison
$ npm --version
```
## Inital setup
### Global packages
```
$ npm install -g bower
```
### Setup initial project structure
**step-0**
Make a parent directory so that bower dependencies are contained within the wwc-attendee project. 
```
$ mkdir wwc-attendee
$ cd wwc-attendee
```
Clone the project and checkout step-0
```
$ git clone https://github.com/sheenathejunglegirl/wwc-attendee.git
$ cd wwc-attendee
$ git checkout step-0
```
### Install dependencies
```
$ bower install
```
### Verify checkout
```
$ cd ..
$ python -m SimpleHTTPServer
```
Open browser to <http://localhost:8000/wwc-attendee/> and you should see a wwc-attendee page with a component summary.

Next [[Create Circle Component]]
