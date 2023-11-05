##  Get All SustainabilityScore
```javascript
  router.get('/score', (req, res) => {
    const query = 'SELECT * FROM SustainabilityScore';
  
    pool.getConnection((err, connection) => {
      if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
      }
  
      connection.query(query, (err, result) => {
        connection.release();
  
        if (err) {
          console.log(err);
          res.status(500).send('Internal Server Error');
          return;
        }
  
        console.log('Query Result:', result); // Add this line for debugging
  
        if (result.length === 0) {
          console.log('No data found'); // Add this line for debugging
        }
  
        res.json(result);
      });
    });
  });

```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/allsearch.jpg)
***
## Get SustainabilityScore by user-id
```javascript
    router.get('/score/:UserID', (req, res) => {
      const UserID = req.params.UserID;
      const query = 'SELECT * FROM SustainabilityScore WHERE UserID = ?';
  
      pool.getConnection((err, connection) => {
        if (err) {
          console.log(err);
          res.status(500).send('Internal Server Error');
          return;
        }
  
        connection.query(query, [UserID], (err, result) => {
          connection.release();
  
          if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
          }
  
          res.json(result);
        });
      });
    });

  
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/onescore.jpg)
***
