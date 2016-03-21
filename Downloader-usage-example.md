Sample of script where download order does not matter:
```PHP
// Request the data
Downloader::beginDownload([
	'url' => 'http://localhost/data_query.php',
	'data' => [
		'type' => '1',
	]
]);
Downloader::beginDownload([
	'url' => 'ttp://localhost/data_query.php',
	'data' => [
		'type' => '2',
	]
]);

// You can do something in between while the data is being requested and downloaded

// Now when you finally need the requested data you can wait for it to arrive ... or fail.
while( Downloader::isActive() ) {
	$id = Downloader::waitAnyDownload(10);
	if( $id === false || $id == -1 )
		break;
	if( $id == 0 ) {
		echo 'This takes too long';
		break;
	}
	print_r(Downloader::endDownload($id));
}
```

Sample of script that handles downloads in specific order:
```PHP
// Request the data
$dl1 = Downloader::beginDownload([
	'url' => 'http://localhost/data_query.php',
	'data' => [
		'type' => '1',
	]
]);
$dl2 = Downloader::beginDownload([
	'url' => 'ttp://localhost/data_query.php',
	'data' => [
		'type' => '2',
	]
]);

// You can do something in between while the data is being requested and downloaded

// Now when you finally need the requested data you can wait for it to arrive ... or fail.
// First we need the data of type 2
print_r(Downloader::endDownload($dl2));
// Then of type 1
print_r(Downloader::endDownload($dl1));
```