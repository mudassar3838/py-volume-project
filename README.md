# py-volume-project

This project contains a Python application. Below are the basic details:

## Project Structure
- `app.py`: Main Python application file.
- `Dockerfile`: Docker configuration to containerize the application.

## How to Run

### Locally
1. Make sure you have Python 3 installed.
2. Run the application:
   ```bash
   python3 app.py
   ```

### Using Docker
1. Build the Docker image:
   ```bash
   docker build -t py-volume-project .
   ```
2. Run the Docker container:
   ```bash
   docker run --rm py-volume-project
   ```

## Requirements
- Python 3
- Docker (optional, for containerization)

## Author
Mudassar
