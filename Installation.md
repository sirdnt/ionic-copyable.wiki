Start with ionic is pretty easy
### 1. Install [nodejs](https://nodejs.org/en/download/)
### 2. Install ionic via npm:
```bash
npm install -g ionic
```
### 3. Init project
```bash
ionic start myApp tabs //start an app with template tabs
```
check supported template
```bash
ionic start --list
```
### 4. Run project
```bash
cd myApp 
ionic serve
//or
ionic serve --external // can test with local lan
//or
ionic serve --devapp // can test with ionic dev app from store
// other mode can found here ionic serve --help
```