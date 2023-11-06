## Search for user profile table by UserID and  Username
```JavaScript
router.get('/search', (req, res) => {
    const { UserID, Username } = req.query;
    const query = `
        SELECT *
        FROM userprofiles
        WHERE UserID LIKE ? AND Username LIKE ?`;

    pool.getConnection((err, connection) => {
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }

        connection.query(query, [`%${UserID}%`, `%${Username}%`], (err, rows) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/s_search.png)
## Search by interest in user profile table
```JavaScript
router.get('/interest', (req, res) => {
    const { Interests } = req.query;
    const query = `
        SELECT *
        FROM userprofiles
        WHERE Interests LIKE ? `;

    pool.getConnection((err, connection) => {
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }

        connection.query(query, [`%${Interests}%`], (err, rows) => {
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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/s_interest.png)
## Get all user
```JavaScript
router.get('/', (req, res) => {
    const query = 'SELECT * FROM userprofiles';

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
![insert](https://github.com/sajaTobasi/advance_project/blob/main/img/s_get.png)
## Get user by usertID
```JavaScript
router.get('/:userID', (req, res) => {
    const userID = req.params.userID;
    const query = 'SELECT * FROM userprofiles WHERE userID = ?';

    pool.getConnection((err, connection) => {
        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }

        connection.query(query, [userID], (err, result) => {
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