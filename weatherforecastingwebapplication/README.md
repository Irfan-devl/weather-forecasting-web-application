# Weather Application

A simple weather application that displays current weather conditions.

## Requirements

- Python 3.10 or higher
- Internet connection

## How to Run

### Easy Method (Windows)

1. Simply double-click the start.bat file
2. The application will automatically find Python, install dependencies, and start the server

### Manual Method

1. Install Python from [python.org](https://www.python.org/downloads/)
2. Open a command prompt or terminal in this folder
3. Install the required packages:
   
   pip install -r requirements.txt
   
4. Navigate to the weatherProject directory:
   
   cd weatherProject
   
5. Run the development server:
   
   python manage.py runserver
   
6. Open your browser and go to: http://127.0.0.1:8000/

## Troubleshooting

If you encounter the error "No Python at [path]", it means the application cannot find Python at the expected location. Try:

1. Making sure Python is installed
2. Adding Python to your system PATH
3. Using the start.bat file which will attempt to find Python automatically

## Accessing from Other Devices

To access the application from other devices on your network:

1. Find your computer's IP address (run ipconfig in command prompt)
2. Run the server with:
   
   python manage.py runserver 0.0.0.0:8000
   
3. On other devices, navigate to: http://[your-ip-address]:8000/