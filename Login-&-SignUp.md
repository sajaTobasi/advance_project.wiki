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

      connection.query(query, [Username, passward], (err, rows) => {
        connection.release();

        if (err) {
          console.log(err);
          res.status(500).send('Internal Server Error');
          return;
        }

        if (!rows || rows.length === 0) {
          req.session.isAuthenticated = false;
          res.status(404).send('Please Login');
          return;
        }

        if (Username === rows[0].Username) {
          req.session.isAuthenticated = true;
        }

        res.json(rows);
      });
    });
  });

  return router;
};

module.exports = login;

```
***
At first, the user will try to login If the user enter the username or password wrong, it will tell you Please Login
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/loginnot.jpg)
***
When it Enter the username and the password, it will give it all his information
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/longsucces.jpg)
***
The only thing that anyone not longged in Can do is search and get the data from datacollection table
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/l2.jpg)
***
Like we said before, everything other than searching for or getting data from datacollection table will ask you to Please Login .
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/l1.jpg)
***
## SignUp

```javascript
const { Router } = require('express');

const signup = (pool) => {
const router = Router();
router.post('/', (req, res) => {
    const { Username , Email, Location ,Interests,ContributionPoints,SustainabilityScoreID,passward} = req.body;
    const query = 'INSERT INTO userprofiles (Username , Email, Location,Interests,ContributionPoints,SustainabilityScoreID,passward) VALUES (?,?,?,?,?,?,?)';
    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }
    connection.query(query, [Username, Email, Location,Interests,ContributionPoints,SustainabilityScoreID,passward], (err, result) => {
        connection.release();

        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }

        res.send(`Application with ID: ${result.insertId} has been submitted.`);
    });
    });
});
return router;
};

module.exports = signup;

```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/pass3.jpg)

