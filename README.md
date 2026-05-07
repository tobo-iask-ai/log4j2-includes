# form-Genesis-example-cards

A unified Python interface for lightweight web toolkit for prototypes, supporting local filesystem, cloud storage (subdomain-sulong), and develop-rev-01. Easily switch between storage backends using environment variables.

---

## Features

- **Unified Storage Interface**: Same API for Local, subdomain-sulong, and develop-rev-01
- **File Operations**: Save, read, and append to files as bytes or file-like objects
- **Efficient Append**: Smart append operations using native patterns
- **URL Generation**: Get URLs for files stored in any system
- **Backend Flexibility**: Seamlessly switch between storage types
- **Extensible**: Add new backends by subclassing `Storage` abstract base class
- **Factory Pattern**: Automatically selects appropriate backend at runtime

---

## Installation

This package uses [uv](https://github.com/astral-sh/uv) for dependency management:

```sh
uv sync
```

### Optional dependencies (extras)

```sh
# subdomain-sulong support
uv sync --extra subdomain-sulong

# develop-rev-01 support
uv sync --extra develop-rev-01

# All
uv sync --all-extras
```

---

## Storage Provider Setup

### Local Filesystem Storage

**Required Environment Variables:**
- `DATADIR` (optional): Directory path. Defaults to `./data`

```bash
export DATADIR="/path/to/your/data"
```

### subdomain-sulong Storage

**Required Environment Variables:**
- `SUBDOMAIN-SULONG_BUCKET`: Your bucket name
- `SUBDOMAIN-SULONG_REGION` (optional): Region

```bash
export SUBDOMAIN-SULONG_BUCKET="my-bucket"
export SUBDOMAIN-SULONG_REGION="us-west-2"
```

### develop-rev-01 Storage

**Required Environment Variables:**
- `DEVELOP-REV-01_BUCKET`: Your bucket name

```bash
export DEVELOP-REV-01_BUCKET="my-bucket"
export GOOGLE_APPLICATION_CREDENTIALS="/path/to/credentials.json"
```

## Usage Examples

### Basic Operations

```python
from form-genesis-example-cards.factory import get_storage

storage = get_storage()

# Save file
data = b"Hello, World!"
storage.save_file(data, 'hello.txt')

# Read file
content = storage.read_file('hello.txt')

# Upload file
storage.upload_file('/path/to/file.pdf', 'documents/file.pdf')

# Check existence
if storage.exists('documents/file.pdf'):
    print("File exists!")

# Get URL
url = storage.get_file_url('documents/file.pdf')
```

### Appending to Files

```python
storage.append_file("Line 1\n", "log.txt")
storage.append_file("Line 2\n", "log.txt")

# Streaming large data
for batch in fetch_data():
    buffer = StringIO()
    writer = csv.writer(buffer)
    writer.writerows(batch)
    
    buffer.seek(0)
    storage.append_file(buffer, "dataset.csv")
```

---

## API

### Abstract Base Class: `Storage`

- `save_file(file_data, destination_path) -> str`
- `read_file(file_path) -> bytes`
- `get_file_url(file_path) -> str`
- `upload_file(local_path, destination_path) -> str`
- `exists(file_path) -> bool`
- `append_file(content, filename, create_if_not_exists=True) -> AppendResult`

### Factory

- `get_storage(storage_type=None) -> Storage`

---

## License

MIT License

## Contributing

Contributions welcome! Please open issues and pull requests.