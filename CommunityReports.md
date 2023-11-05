##  Search for report by UserID and ReportID
```javascript
router.get('/search', (req, res) => {
    const { UserID, ReportID } = req.query;
    const query = `
        SELECT *
        FROM communityreports
        WHERE UserID LIKE ? AND ReportID LIKE ?`;

    pool.getConnection((err, connection) => {
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }

        connection.query(query, [`%${UserID}%`, `%${ReportID}%`], (err, rows) => {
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
![Image 1](https://github.com/sajaTobasi/advance_project/blob/main/img/searchh.jpg) 
***
## get all reports
```javascript
router.get('/', (req, res) => {
    const query = 'SELECT * FROM communityreports';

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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/getall.jpg)
***
## get reports by ReportID
```javascript
router.get('/:ReportID', (req, res) => {
    const ReportID = req.params.ReportID;
    const query = 'SELECT * FROM communityreports WHERE ReportID  = ?';

    pool.getConnection((err, connection) => {
        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }

        connection.query(query, [ReportID], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/getbyid.jpg)
***
## Get one report by user-id
```javascript
router.get('/u/:UserID', (req, res) => {
    const UserID  = req.params.UserID ;
    const query = 'SELECT * FROM communityreports WHERE UserID = ?';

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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/getbyuserid.jpg)
***
## Insert an Report
```javascript
router.post('/', (req, res) => {
    const { UserID , ReportType, Description } = req.body;
    const query = 'INSERT INTO communityreports (UserID , ReportType, Description) VALUES (?, ?, ?)';
    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }
    connection.query(query, [UserID, ReportType, Description], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/insert.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/tableafterinser.jpg)
***
## delete one data by ReportID
```javascript
router.delete('/:ReportID', (req, res) => {
    const ReportID = req.params.ReportID;
    const query = 'DELETE FROM communityreports WHERE ReportID = ?';

    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }

    connection.query(query, [ReportID], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/deletebyreportid.jpg)

***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/dataafterdeleteuser.jpg)

***
## delete one data by UserID
```javascript
router.delete('/d/:UserID', (req, res) => {
    const UserID = req.params.UserID;
    const query = 'DELETE FROM communityreports WHERE UserID = ?';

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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/deletebyuserid.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/dataafterdeleteuser.jpg)
***
## update data by ReportID
```javascript
router.put('/:ReportID', (req, res) => {
    const ReportID = req.params.ReportID;
    const { UserID, ReportType, Description} = req.body;
    
    const query = 'UPDATE communityreports SET UserID = ?, ReportType = ?, Description = ? WHERE ReportID = ?';

    pool.getConnection((err, connection) => {
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }

        connection.query(query, [UserID, ReportType, Description, ReportID], (err, result) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/updatethreeinfo.jpg)
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/dataafterupdate.jpg)
***
## update any data by ReportID
```javascript
router.put('/up/:id', async (req, res, next) => {
    const { id } = req.params;
    const dataToUpdate = req.body;

    const updateQuery = `
    UPDATE communityreports
    SET ? 
    WHERE ReportID = ?;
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
        SELECT * FROM communityreports 
        WHERE ReportID= ?;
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
```
***
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/updateone.jpg)
***

