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
	client := NewClientBus("localhost:2015", "/_client_bus_")
	client.Subscribe("main:calculator", calculator, "localhost:2010", "/_server_bus_")
	client.Start();
}
```

### Server program
```go
func main() {
	bus := NewServerBus(":2010", "/_server_bus_")
	wg := sync.WaitGroup{}
	wg.Add(1)
	go bus.Start() // "/debug/_server_bus_"
	time.Sleep(time.Second * 10)
	fmt.Println("Server publishing ...")
	bus.Publish("main:calculator", 4, 6)
	wg.Done()
}
```

Also see client_server_test.go

RPC approach allows for cross process events for different programs locally and across a network

Possible todos / improvements:
- client.go should not hide Publish method - will allow client to be used as a local event bus like the server can
- merge client.go and server.go and have one bus end point, i.e. a single network bus that can be subscribed to remotely and can publish events remotely as well