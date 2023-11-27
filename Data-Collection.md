## Login test Function 
```javascript
const authenticateUser = (req, res, next) => {
    if (req.session.isAuthenticated) {
      return next();
    } else {
      res.status(401).send('Please login');
    }
  };
```
***

## Search by user_id and resource_id and humidity 
```javascript
   router.get('/search', (req, res) => {
    const { user_id, resource_id, humidity } = req.body;
    
    const query = `
      SELECT *
      FROM datacollection
      WHERE user_id LIKE ? AND resource_id LIKE ? AND humidity >= ?
    `;
    const user_idFilter = `%${user_id || ''}%`;
    const resource_idFilter = `%${resource_id || ''}%`;
    const humidityFilter = humidity || 0;

    pool.getConnection((err, connection) => {
      if (err) throw err;

      connection.query(query, [user_idFilter, resource_idFilter, humidityFilter], (err, rows) => {
        connection.release();

        if (err) {
          console.log(err);
          res.status(500).send('Internal Server Error');
          return;
        }
        res.json(rows);
      });
    });
  });

  
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/search.jpg)
***

## Insert an DataCollection
```javascript
  router.post('/',authenticateUser,(req, res) => {
    const { user_id, resource_id, airquality, temperature, humidity, waterquality, biodiversitymetrics } = req.body;
    const query = 'INSERT INTO datacollection (user_id, resource_id, airquality, temperature, humidity, waterquality, biodiversitymetrics,total) VALUES (?, ?, ?,?, ?, ?, ?, ?)';
    const sustainabilityScoreQuery = `
      UPDATE SustainabilityScore ss
      SET TotalPoints = COALESCE(?, 0) + COALESCE(ss.TotalPoints, 0)
      WHERE ss.UserID = ?;
    `;
    const query3 = `
      UPDATE userprofiles ss
      SET ContributionPoints = COALESCE(?, 0) + COALESCE(ss.ContributionPoints, 0)
      WHERE ss.UserID = ?;
    `;
  
    pool.getConnection((err, connection) => {
      if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error 1');
        return;
      }
      const total = airquality + temperature + humidity + waterquality + biodiversitymetrics;
      const one=1;
      connection.query(query, [user_id, resource_id, airquality, temperature, humidity, waterquality, biodiversitymetrics,total], (err, result) => {
        connection.release();
  
        if (err) {
          console.log(err);
          res.status(500).send('Internal Server Error 2');
          return;
        }
        
        
        
        connection.query(sustainabilityScoreQuery, [total, user_id], (err) => {
          if (err) {
            connection.rollback(() => {
              console.log(err);
              res.status(500).send('Internal Server Error 3');
            });
            return;
          }
                  connection.query(query3, [ one , user_id], (err) => {
                    if (err) {
                      connection.rollback(() => {
                        console.log(err);
                        res.status(500).send('Internal Server Error 4');
                      });
                      return;
                    }});
  
          res.json({ result: total, message: `Data with ID: ${result.insertId} has been submitted.` });
        });
      });
    });
  });
  
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/insert1.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/inser2.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/update2.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/update3.jpg)
***


## Get All DataCollection
```javascript
  router.get('/', (req, res) => {
    const query = 'SELECT * FROM datacollection';

    pool.getConnection((err, connection) => {
      if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
      }

      connection.query(query, [], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/gett.jpg)

***


## Get one data by data_id
```javascript
  router.get('/:data_id', (req, res) => {
    const data_id = req.params.data_id;
    const query = 'SELECT * FROM datacollection WHERE data_id = ?';

    pool.getConnection((err, connection) => {
      if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
      }

      connection.query(query, [data_id], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/searchdata_id.jpg)

***


## Get one data by user-id
```javascript
 router.get('/user/:user_id', (req, res) => {
    const user_id = req.params.user_id;
    const query = 'SELECT * FROM datacollection WHERE user_id = ?';
    const query1 = 'SELECT TotalPoints FROM SustainabilityScore WHERE UserID = ?';

    pool.getConnection((err, connection) => {
      if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
      }

      connection.query(query, [user_id], (err, result) => {
        connection.release();

        if (err) {
          console.log(err);
          res.status(500).send('Internal Server Error');
          return;
        }
        connection.query(query1, [user_id], (err, ret) => {
        
          if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error2');
            return;
          }
    
          if (ret.length === 0) {
            res.status(404).send('Data not found');
            return;
          }


          res.json({
            totalPoints: ret[0].TotalPoints,
            result: result
          });
          
      });
    });
  });
});
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/searchuser_id.jpg)

***
## Get one data by resource_id
```javascript
    router.get('/resource/:resource_id', (req, res) => {
        const resource_id = req.params.resource_id;
        const query = 'SELECT * FROM datacollection WHERE resource_id = ?';
    
        pool.getConnection((err, connection) => {
          if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
          }
    
          connection.query(query, [resource_id], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/searchresource_id.jpg)

***
## update data by user-id
```javascript
      router.put('/:data_id',authenticateUser, (req, res) => {
        const data_id = req.params.data_id;
        const {airquality, temperature, humidity, waterquality, biodiversitymetrics,user_id } = req.body;
        const query1 = 'SELECT total, user_id FROM datacollection WHERE data_id = ?';
        const query = 'UPDATE datacollection SET airquality = ?, temperature = ?, humidity = ?, waterquality = ?, biodiversitymetrics = ?, total = ? WHERE data_id = ?';
        const sustainabilityScoreQuery = `
        UPDATE SustainabilityScore ss
        SET TotalPoints = COALESCE(?, 0) + COALESCE(ss.TotalPoints, 0)
        WHERE ss.UserID = ?;
      `;

        pool.getConnection((err, connection) => {
            if (err) {
                console.log(err);
                res.status(500).send('Internal Server Error1');
                return;
            }
            connection.query(query1, [data_id], (err, ret) => {
        
              if (err) {
                console.log(err);
                res.status(500).send('Internal Server Error2');
                return;
              }
        
              if (ret.length === 0) {
                res.status(404).send('Data not found');
              } else {
                const total=airquality+ temperature+ humidity+ waterquality+ biodiversitymetrics;
            connection.query(query, [ airquality, temperature, humidity, waterquality, biodiversitymetrics,total ,data_id], (err, result) => {
              
                if (err) {
                    console.log(err);
                    res.status(500).send('Internal Server Error3');
                    return;
                }
                console.log(total);
                console.log(ret[0].total);
                const i =  total -  ret[0].total;
                console.log(i);

                connection.query(sustainabilityScoreQuery, [i, ret[0].user_id], (err) => {
                  if (err) {
                    connection.rollback(() => {
                      console.log(err);
                      res.status(500).send('Internal Server Error');
                    });
                    return;
                  }
                
                  connection.commit((err) => {
                    if (err) {
                      connection.rollback(() => {
                        console.log(err);
                        res.status(500).send('Internal Server Error');
                      });
                      return;
                    }
                
                    // If there are no errors, the transaction is committed, and the update is complete
                    res.json({ result: i, message: `Data with ID: ${result.insertId} has been submitted.` });
                  });
                });
                
                });
        }
      }); 
        });
    });
    
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/updatedataid.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/update1.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/update4.jpg)
***
## Delete data by user-id
```javascript
      router.delete('/:data_id',authenticateUser, (req, res) => {
        const data_id = req.params.data_id;
        const query = 'DELETE FROM datacollection WHERE data_id = ?';
        const query1 = 'SELECT total, user_id FROM datacollection WHERE data_id = ?';
        const sustainabilityScoreQuery = `
        UPDATE SustainabilityScore ss
        SET TotalPoints = COALESCE(?, 0) + COALESCE(ss.TotalPoints, 0)
        WHERE ss.UserID = ?;
      `;
      const query3 = `
      UPDATE userprofiles ss
      SET ContributionPoints = COALESCE(?, 0) + COALESCE(ss.ContributionPoints, 0)
      WHERE ss.UserID = ?;
    `;
    
        pool.getConnection((err, connection) => {
          if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
          }
          connection.query(query1, [data_id], (err, ret) => {
        
            if (err) {
              console.log(err);
              res.status(500).send('Internal Server Error2');
              return;
            }
      
            if (ret.length === 0) {
              res.status(404).send('Data not found');
            } else {
              const i = 0-ret[0].total;
              const one = 0-1;
             // console.log(i);
              connection.query(sustainabilityScoreQuery, [i, ret[0].user_id], (err) => {
                if (err) {
                  connection.rollback(() => {
                    console.log(err);
                    res.status(500).send('Internal Server Error');
                  });
                  return;
                }
              
                connection.commit((err) => {
                  if (err) {
                    connection.rollback(() => {
                      console.log(err);
                      res.status(500).send('Internal Server Error');
                    });
                    return;
                  }
            
                });
              });

              connection.query(query, [data_id], (err) => {
                if (err) {
                  console.log(err);
                  res.status(500).send('Internal Server Error');
                } else {

                  connection.query(query3, [ one , ret[0].user_id], (err) => {
                    if (err) {
                      connection.rollback(() => {
                        console.log(err);
                        res.status(500).send('Internal Server Error 4');
                      });
                      return;
                    }});
                  res.status(200).send('Success');
                }
                connection.release();
              });
        }}
      )});
        
        });
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/delete.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/delete1.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/delete2.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/delete3.jpg)
***
