# Advance project
## educationalresourses
### insert
router.post('/', (req, res) => {
    const { UserID, Title, Category, Content, Link } = req.body;
    const query = 'INSERT INTO EducationalResources (UserID, Title, Category, Content, Link) VALUES (?, ?, ?, ?, ?)';

    pool.getConnection((err, connection) => {
        if (err) {
            console.log(err);
            res.status(500).send('Internal Server Error');
            return;
        }
        connection.query(query, [UserID, Title, Category, Content, Link], (err, result) => {
            connection.release();
            if (err) {
                console.log(err);
                res.status(500).send('Internal Server Error');
                return;
            }
            res.send(`Resource with ID: ${result.insertId} has been created.`);
        });
    });
});
### search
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
});
