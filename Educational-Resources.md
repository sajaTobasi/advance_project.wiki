

```javascript
// insert
router.get('/', (req, res) => {
    const query = 'SELECT * FROM EducationalResources';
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
}
<!-- An empty line -->
<!-- This empty line separates code blocks -->
router.get('/', (req, res) => {

    const query = 'SELECT * FROM EducationalResources';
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
}

