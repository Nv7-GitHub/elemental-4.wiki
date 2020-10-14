Elemental 4 is highly customizable. To add in your own database, set up a [firebase](https://firebase.google.com) project. Next, make a *.go file. I called mine `credentials.go`, but it doesn't really matter. Put the following content in the file you created using the config given by firebase:
```go
// +build wasm
package main

const (
	apiKey         string = `API_KEY`
	databaseURL    string = `https://[PROJECT-ID].firebaseio.com`
	serviceAccount string = `SERVICE_ACCOUNT` // To get this, go to the project settings, go into the "Service Accounts" tab, and press "Generate New Private Key". Then, copy the JSON into this string.
)

```
 Generate the code using the command `go generate`. Finally, use `go run dist.go`. The HTML and JS files are already set up. The files in the `dist` folder contain Elemental 4, using your database. Upload them to any hosting service, there isn't a backend! I am currently using Firebase Hosting. These instructions have a lot of room for error, contact me if need help by raising an issue.