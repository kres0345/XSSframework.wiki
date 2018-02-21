### Basics
Payloads simply are the JavaScript code to use in the XSS.

### Creating a custom payload
##### NOTE: you can change `example` with anything.
1. Name the custom script `example.js` and place it inside the `Payloads` folder.
2. Check the payload is installed correctly by using the command `payloads`, the result should be:
![alt text](https://github.com/kres0345/XSSframework/raw/master/docs/images/payloadsCommand.png "'payloads' command output.")
2. Use `prepare` command inside XSS shell:
`prepare example.js`