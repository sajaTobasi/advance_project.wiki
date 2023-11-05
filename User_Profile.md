# Search for report
```JavaScript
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

``` *