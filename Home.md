Welcome to the resolv_wrapper wiki!

## Building

```
mkdir obj
cd obj
cmake ..
make
sudo make install
```

### Running Tests

```
mkdir obj
cd obj
cmake -D UNIT_TESTING=true ..
make
make test
```