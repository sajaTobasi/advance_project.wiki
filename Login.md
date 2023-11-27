## User Login Function
```javascript
const { Router } = require('express');

const login = (pool) => {
  const router = Router();

  router.get('/', (req, res) => {
    const { Username, passward } = req.body;
    const query = `
      SELECT *
      FROM userprofiles
      WHERE Username LIKE ? AND passward LIKE ?`;

    pool.getConnection((err, connection) => {
      if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
      }

```
***
at first the user will try to login if the user enter the username or the password is wrong thin it will tell you Please Login
***

![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/longsucces.jpg)
***



