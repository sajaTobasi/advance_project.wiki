# Advance Project

## Educational Resources

### Retrieve All Resources

```javascript
// Retrieve all resources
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
// Search
router.get('/', (req, res) => {
 console.log("This is a code block.");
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

