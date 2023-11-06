#  Create new resource
```javascript
  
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
```
***
![Image 1](https://github.com/sajaTobasi/advance_project/blob/main/img/insertresours.PNG) 

***


# Get All Resources

```javascript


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
```
***
![Image 1](https://github.com/sajaTobasi/advance_project/blob/main/img/getresours.PNG)

***
 
# Get Resource by ID
```javascript

router.get('/:ResourceID', (req, res) => {
    const ResourceID = req.params.ResourceID;
    const query = 'SELECT * FROM EducationalResources WHERE ResourceID = ?';

    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }
    connection.query(query, [ResourceID], (err, result) => {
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
![Image 1](https://github.com/sajaTobasi/advance_project/blob/main/img/getresoursbyid.PNG) 

***

#  Update Resource by ID
```javascript

router.put('/:ResourceID', (req, res) => {
    const ResourceID = req.params.ResourceID;
    const { UserID, Title, Category, Content, Link} = req.body;

    const query = 'UPDATE EducationalResources SET UserID = ?, Title = ?, Category = ?, Content = ?, Link = ? WHERE ResourceID = ?';

    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }
    connection.query(query, [UserID, Title, Category, Content, Link, ResourceID], (err, result) => {
        connection.release();
        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }
        res.send(`Resource with ID: ${ResourceID} has been updated.`);
    });
    });
});
```
***
![Image 1](https://github.com/sajaTobasi/advance_project/blob/main/img/updateresours.PNG) 

***

# Delete Resource by ID
```javascript
  
router.delete('/:ResourceID', (req, res) => {
    const ResourceID = req.params.ResourceID;
    const query = 'DELETE FROM EducationalResources WHERE ResourceID = ?';

    pool.getConnection((err, connection) => {
    if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
    }
    connection.query(query, [ResourceID], (err, result) => {
        connection.release();
        if (err) {
        console.log(err);
        res.status(500).send('Internal Server Error');
        return;
        }
        res.send(`Resource with ID: ${ResourceID} has been deleted.`);
    });
    });
});
```
***

![Image 1](https://github.com/sajaTobasi/advance_project/blob/main/img/deleteresours.PNG) 

