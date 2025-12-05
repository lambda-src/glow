# Glow
A terminal TCP chat client and server you can run written in Elixir

## Installation
First install elixir and erlang then run
```
git clone https://github.com/lambda-src/glow/edit/main/README.md
```

## Running the app
To first start the server simply do
```bash
# after installation cd into glow
cd glow
# start up the elixir shell with the project loaded into it 
iex -S mix
# in the iex shell run the main function
iex> Glow.main()
# it'll ask you if your trying to start a server or a client so type server
server
```
Then answwer the rest of the questions to properly set it up

To start a client follow the steps as listed except when you run Glow.main() answer client insted 
