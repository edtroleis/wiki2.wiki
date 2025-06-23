# Node.js Usage Example

This document provides an example of how to set up and use a basic Node.js application.

## Prerequisites

- Install [Node.js](https://nodejs.org/) (LTS version recommended).
- Install [npm](https://www.npmjs.com/) (comes with Node.js).

## Setting Up the Project

1. Create a new directory for your project:
   ```bash
   mkdir my-node-app
   cd my-node-app
   ```

2. Initialize a new Node.js project:
   ```bash
   npm init -y
   ```

3. Install dependencies (e.g., Express):
   ```bash
   npm install express
   ```

## Writing the Application

1. Create a file named `app.js`:
   ```javascript
   // app.js
   const express = require('express');
   const app = express();
   const port = 3000;

   app.get('/', (req, res) => {
       res.send('Hello, Node.js!');
   });

   app.listen(port, () => {
       console.log(`App running at http://localhost:${port}`);
   });
   ```

2. Run the application:
   ```bash
   node app.js
   ```

3. Open your browser and navigate to `http://localhost:3000`. You should see the message **Hello, Node.js!**.

## Project Structure

```
my-node-app/
├── app.js
├── package.json
├── node_modules/
```

## Additional Tips

- Use `nodemon` for automatic restarts during development:
  ```bash
  npm install -g nodemon
  nodemon app.js
  ```

- Add scripts to `package.json` for easier commands:
  ```json
  "scripts": {
      "start": "node app.js",
      "dev": "nodemon app.js"
  }
  ```

Run the app using:
```bash
npm run start
# or
npm run dev
```

## Resources

- [Node.js Documentation](https://nodejs.org/en/docs/)
- [Express Documentation](https://expressjs.com/)


[Index](https://github.com/edtroleis/wiki-index/wiki)