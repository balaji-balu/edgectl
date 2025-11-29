// add app
go run main.go co add app --name app1 --artifact https://github.com/edge-orchestration-platform/app-registry


// list app
go run main.go co list apps
 
// deploy app
go run main.go co deploy --app com-northstartida-digitron-orchestrator --site site-1