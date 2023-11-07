## Search for environment alart table
```JavaScript
router.get('/search', (req, res) => {
    const { UserID, AlertID } = req.query;
    const query = `
        SELECT *
        FROM environmentalalerts
        WHERE UserID LIKE ? AND AlertID LIKE ?`;

    pool.getConnection((err, connection) => {
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }

        connection.query(query, [`%${UserID}%`, `%${AlertID}%`], (err, rows) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-search.png)
## get all alarts
```JavaScript
router.get('/', (req, res) => {

    const query = 'SELECT * FROM environmentalalerts';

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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-get.png)
## get alart by AlertID
```JavaScript
router.get('/:AlertID', (req, res) => {
    const AlertID = req.params.AlertID;
    const query = 'SELECT * FROM environmentalalerts WHERE AlertID  = ?';

    pool.getConnection((err, connection) => {
        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }

        connection.query(query, [AlertID], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-getbyalartid.png)
## Get alart by UserID
```JavaScript
router.get('/u/:UserID', (req, res) => {
    const UserID  = req.params.UserID ;
    const query = 'SELECT * FROM environmentalalerts WHERE UserID = ?';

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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-getByUserid.png)
## Insert an alart
```JavaScript
router.post('/', (req, res) => {
    const { UserID , AlertMessage, Threshold ,Triggered_At} = req.body;
    const query = 'INSERT INTO environmentalalerts (UserID , AlertMessage, Threshold,Triggered_At) VALUES (?, ?, ?, ?)';
    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }
    connection.query(query, [UserID, AlertMessage, Threshold,Triggered_At], (err, result) => {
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
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-insert.png)
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-insert1.png)
## delete one data by AlertID
```JavaScript
router.delete('/:AlertID', (req, res) => {
    const AlertID = req.params.AlertID;
    const query = 'DELETE FROM environmentalalerts WHERE AlertID = ?';

    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }

    connection.query(query, [AlertID], (err, result) => {
        connection.release();

        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }

        res.status(200);
        res.json(result);
    });
    });
});
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-deletByAlartid.png)

## delete one data by UserID
```JavaScript
router.delete('/d/:UserID', (req, res) => {
    const UserID = req.params.UserID;
    const query = 'DELETE FROM environmentalalerts WHERE UserID = ?';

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

        res.status(200);
        res.json(result);
    });
    });
});

```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-deletByUserid.png)
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-deletByUserid1.png)
## update data by AlertID
```JavaScript
router.put('/:AlertID', (req, res) => {
    const AlertID = req.params.AlertID;
    const { UserID, AlertMessage, Threshold,Triggered_At} = req.body;
    
    const query = 'UPDATE environmentalalerts SET UserID = ?, AlertMessage = ?, Threshold = ?, Triggered_At = ? WHERE AlertID = ?';

    pool.getConnection((err, connection) => {
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }

        connection.query(query, [UserID, AlertMessage, Threshold,Triggered_At, AlertID], (err, result) => {
            connection.release();

            if (err) {
                console.log(err);
                res.status(500).send('Internal Server Error');
                return;
            }

            res.status(200);
            res.json(result);
        });
    });
});
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-update.png)
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/a-update1.png)
## update any data by AlertID
```JavaScript
router.put('/up/:id', async (req, res, next) => {
    const { id } = req.params;
    const dataToUpdate = req.body;

    const updateQuery = `
    UPDATE environmentalalerts
    SET ? 
    WHERE AlertID = ?;
    `;

    pool.getConnection((err, connection) => {
    if (err) throw err;
    connection.query(updateQuery, [dataToUpdate, id], (err, rows) => {
        connection.release();
        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }

        const selectQuery = `
        SELECT * FROM environmentalalerts 
        WHERE AlertID= ?;
    `;
    pool.getConnection((err, connection) => {
        if (err) throw err;
        connection.query(selectQuery, id, (err, rows) => {
        connection.release();
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }
        res.json(rows);
        });
    });

       // res.json(rows);
    });
    });


});
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/ff.png)
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/fff.png)