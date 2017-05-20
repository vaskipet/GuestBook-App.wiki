# Welcome to the GuestBook-App wiki!

This App was created for PHP course in Laurea University of Applied Sciences.

It is a very simple app for mainly practice:
- Deploy a working site with different features
- Use commenting when coding PHP
- Use GitHub for project handling
- Use different ways to implement PHP-code such as: prepared statements, included files, error handling etc.

Below is an example of a prepared statement used in this app:

`function editComments($conn) {`
	`if (isset($_POST['commentSubmit'])) {`
		`$cid = $_POST['cid'];`
		`$uid = $_POST['uid'];`
		`$date = $_POST['date'];`
		`$message = $_POST['message'];`

		`$stmt = $conn->prepare("UPDATE comments SET message=? WHERE cid=?");`
		`$stmt->bind_param("ss", $edited, $commenter);`

		`$edited = $message;`
		`$commenter = $cid; `
                `$stmt->execute();`

		`$result = $stmt->get_result();`
		`header("Location: index.php");`
	`}`
`}`

