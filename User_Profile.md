# Search for user profile table by UserID or  Username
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

``` *