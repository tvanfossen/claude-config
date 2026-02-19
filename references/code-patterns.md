# Code Patterns Reference

## Object-Oriented with Strong Base Classes

**Base classes contain 80%+ of functional logic. Concrete classes are thin.**

### Python Example

```python
class BaseSensor(ABC):
    def __init__(self, config: SensorConfig):
        self._config = config
        self._logger = logging.getLogger(self.__class__.__name__)

    def read(self) -> SensorReading:
        self._logger.debug(f"Reading from {self.name}")
        raw = self._read_raw()
        return self._process(raw)

    @abstractmethod
    def _read_raw(self) -> bytes: ...

    @abstractmethod
    def _process(self, raw: bytes) -> SensorReading: ...

# Concrete class is THIN
class TemperatureSensor(BaseSensor):
    def _read_raw(self) -> bytes:
        return self._i2c.read(self._config.address, 2)

    def _process(self, raw: bytes) -> SensorReading:
        return SensorReading(value=int.from_bytes(raw) * 0.0625)
```

### C Example

```c
// base_sensor.h - Base "class" with function pointers
typedef struct SensorVtable {
    int (*read_raw)(Sensor* self, uint8_t* buf, size_t len);
    int (*process)(Sensor* self, const uint8_t* raw, SensorReading* out);
} SensorVtable;

typedef struct Sensor {
    const SensorVtable* vtable;
    SensorConfig config;
    Logger* logger;
} Sensor;

// Base implementation - 80% of logic here
int sensor_read(Sensor* self, SensorReading* out) {
    uint8_t buf[SENSOR_MAX_READ];
    LOG_DEBUG(self->logger, "Reading from %s", self->config.name);

    int ret = self->vtable->read_raw(self, buf, sizeof(buf));
    if (ret < 0) {
        LOG_ERROR(self->logger, "Read failed: %d", ret);
        return ret;
    }
    return self->vtable->process(self, buf, out);
}

// temp_sensor.c - Concrete implementation is THIN
static int temp_read_raw(Sensor* self, uint8_t* buf, size_t len) {
    return i2c_read(self->config.address, buf, 2);
}

static int temp_process(Sensor* self, const uint8_t* raw, SensorReading* out) {
    out->value = ((raw[0] << 8) | raw[1]) * 0.0625f;
    return 0;
}

static const SensorVtable temp_vtable = {
    .read_raw = temp_read_raw,
    .process = temp_process,
};
```

### C++ Example

```cpp
// base_sensor.hpp
class BaseSensor {
public:
    explicit BaseSensor(SensorConfig config)
        : config_(std::move(config))
        , logger_(Logger::get(config_.name)) {}

    virtual ~BaseSensor() = default;

    SensorReading read() {
        logger_.debug("Reading from {}", config_.name);
        auto raw = read_raw();
        return process(raw);
    }

protected:
    virtual std::vector<uint8_t> read_raw() = 0;
    virtual SensorReading process(std::span<const uint8_t> raw) = 0;

    SensorConfig config_;
    Logger& logger_;
};

// temp_sensor.cpp - Concrete is THIN
class TemperatureSensor : public BaseSensor {
protected:
    std::vector<uint8_t> read_raw() override {
        return i2c_.read(config_.address, 2);
    }

    SensorReading process(std::span<const uint8_t> raw) override {
        int16_t raw_val = (raw[0] << 8) | raw[1];
        return SensorReading{.value = raw_val * 0.0625f};
    }
};
```

**NOT interfaces. NOT stubs. REAL implementations in base classes.**

---

## Logging Patterns

### C Logging

```c
int connection_open(Connection* conn, const char* address) {
    LOG_INFO(conn->logger, "Opening connection to %s", address);

    int ret = transport_connect(conn->transport, address);
    if (ret < 0) {
        LOG_ERROR(conn->logger, "Connection failed to %s: %s",
                  address, strerror(-ret));
        return ret;
    }

    LOG_INFO(conn->logger, "Connected to %s", address);
    return 0;
}
```

### Python Logging

```python
def connect(self, address: str) -> bool:
    self._logger.info(f"Connecting to {address}")
    try:
        result = self._do_connect(address)
        self._logger.info(f"Connected to {address}")
        return result
    except ConnectionError as e:
        self._logger.error(f"Connection failed to {address}: {e}", exc_info=True)
        raise
```
