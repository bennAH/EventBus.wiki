Both "server" and "client" are both just rpc services composed of an event bus. (They both should probably could be combined as one)

## Client
* RPC service
* An EventBus
* Subscribe/SubscribeOnce service -  tells "Server" an address/path to send a topic's events to, subscribes fn to local event bus
```go
type SubscribeArg struct {
	ClientAddr    string
	ClientPath    string
	ServiceMethod string
	SubscribeType SubscribeType
	Topic         string
}
```
* Publish service - gets events published from a "Server" and publishes to local event bus

### Server
* RPC service
* An EventBus
* Can be used as a local event bus
* Register service - creates a callback fn to send an event to a specified server/path for a topic on publish, subscribes callback to topic in local event bus
```go
type SubscribeArg struct {
	ClientAddr    string
	ClientPath    string
	ServiceMethod string
	SubscribeType SubscribeType
	Topic         string
}
```
* Callback is an rpc call to remote program's service method with topic, event args
```go
type ClientArg struct {
	Args  []interface{}
	Topic string
}
```

## Example

### Client program
```go
func calculator(a, b int) {
	fmt.Printf("%d\n", a+b)
}

func main() {
	client := NewClient("localhost:2015", "/_client_bus_", New())
	client.Subscribe("main:calculator", calculator, "localhost:2010", "/_server_bus_")
	clientService := NewClientService(client)
	StartClient(clientService)
}
```

### Server program
```go
func main() {
	server := NewServer(":2010", "/_server_bus_", New())
        serverService := NewServerService(server)

	wg := sync.WaitGroup{}
	wg.Add(1)
	go StartServer(serverService)

        // only for demoing
        // wait for client program to start up before publishing
	time.Sleep(time.Second * 10) 

	server.EventBus().Publish("main:calculator", 4, 6)

	wg.Done()
}
```

Also see network_bus_test.go

RPC approach allows for cross process events for different programs locally and across a network

