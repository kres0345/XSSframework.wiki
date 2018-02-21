### Basics
Payloads simply are the JavaScript code to be inserted into a Method.

### Creating a custom payload
##### NOTE: you can replace `example` with anything.
1. Name the custom script `example.js` and place it inside the `Payloads` folder.
2. Check the payload is installed correctly by using the command `payloads`, the result should be:
![alt text](https://github.com/kres0345/XSSframework/raw/master/docs/images/payloadsCommand.png "'payloads' command output.")
3. Use `prepare` command inside XSS shell:
`prepare example.js 1` the '1' is the method chosen, you can type `methods` to see the different methods.
4. OPTIONAL: Create a .info file. The file should be named `example.js.info`, and placed in `Payloads` folder. Then the user can type `info example.js` to see the contents of the info file.

## Note: 
The `example.js` and `example.js.info` are actual files inside the `Payloads` folder and do contain more information on how to create the respective file.