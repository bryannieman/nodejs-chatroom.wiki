Welcome to the nodejs-chatroom wiki!

This is a chatroom server running in Node JS. Easy and Quick setup.

##Steps
1. install related package with npm. This will install Express and Socket.IO  
`npm install`

2.  Configure the port number if needed  
Edit "index.js". locate the line with "var port=8080;", edit the port number as you wish

3. Start server  
`node index`

4. Connect with Client  
Client user could connect to the server with `http://<ip address>:<port>` in browser