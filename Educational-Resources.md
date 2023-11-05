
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
console.log("Code block 1");

## Python Code Example

```python
def hello_world():
    print("Hello, World!")

# Call the function
hello_world()



//search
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

