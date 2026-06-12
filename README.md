SSH Bruteforce Tool

A Python-based SSH credential testing utility designed for authorized security assessments and penetration testing. This tool attempts to validate SSH credentials against target servers by systematically testing username and password combinations with advanced error handling and progress tracking.

Disclaimer and Legal Notice

This tool is provided for educational and authorized security testing purposes only. Users must comply with all applicable laws and regulations in their jurisdiction. Unauthorized access to computer systems is illegal. Always obtain proper authorization before testing any system that you do not own or have explicit permission to test. The author is not responsible for any misuse or damage caused by this tool.

Features

- SSH credential validation with timeout and retry handling
- Real-time progress tracking and status reporting
- Support for customizable password lists
- Automatic credential saving upon successful authentication
- Robust error handling for various SSH and network exceptions
- Rate limit detection and adaptive retry logic
- Color-coded terminal output for improved readability
- Multi-threaded connection attempts to improve performance
- Comprehensive command-line interface with detailed help

Requirements

- Python 3.6 or higher
- paramiko - SSH protocol implementation
- colorama - Cross-platform colored terminal text

Installation

Clone the Repository

```bash
cd project-tools
git clone https://github.com/gagaltotal/Bruteforce-SSH.git
cd Bruteforce-SSH
```

Set Up Python Virtual Environment

Create a virtual environment to isolate project dependencies:

```bash
python3 -m venv venv
```

Activate the Virtual Environment

On Linux and macOS:

```bash
source venv/bin/activate
```

On Windows:

```bash
venv\Scripts\activate
```

Install Dependencies

```bash
pip install --upgrade pip
pip install -r requirements.txt
```

Verify Installation

```bash
python bruteforce_ssh.py --help
```

Usage

![Screen Capture](https://raw.githubusercontent.com/gagaltotal/Bruteforce-SSH/refs/heads/main/Screenshot%20from%202026-06-12%2014-09-12.png)

Display Help Information

![Screen Capture](https://raw.githubusercontent.com/gagaltotal/Bruteforce-SSH/refs/heads/main/Screenshot%20from%202026-06-12%2014-09-55.png)

```bash
python bruteforce_ssh.py --help
```

Output:

```
usage: bruteforce_ssh.py [-h] [-P PASSLIST] [-u USER] host

SSH Bruteforce Python script.

positional arguments:
  host                      Hostname or IP Address of SSH Server to bruteforce.

optional arguments:
  -h, --help                Show this help message and exit
  -P PASSLIST, --passlist PASSLIST
                            File containing password list, one per line.
  -u USER, --user USER      Host username for SSH authentication.
```

Basic Usage Example

Test SSH credentials on target server 192.168.1.101 with username root using passwords from wordlist.txt:

```bash
python bruteforce_ssh.py 192.168.1.101 -u root -P wordlist.txt
```

Advanced Usage Example

Test with domain name instead of IP address:

```bash
python bruteforce_ssh.py example.com -u admin -P passwords.txt
```

Test with different username:

```bash
python bruteforce_ssh.py 192.168.1.50 -u ubuntu -P wordlist.txt
```

Expected Output

The tool will display:

- Progress bar showing percentage of passwords tested
- Current password being tested
- Connection status (success, timeout, failed, etc.)
- Total passwords tested vs. total in list
- Successful credentials saved to credentials.txt

Deactivating Virtual Environment

When finished, deactivate the virtual environment:

```bash
deactivate
```

Project Structure

```
Bruteforce-SSH/
├── bruteforce_ssh.py       Main application script
├── requirements.txt        Python dependencies
├── wordlist.txt           Sample password list
├── README.md              Project documentation
└── credentials.txt        Output file for found credentials (auto-generated)
```

Configuration

Password List Format

The password list file should contain one password per line. Example wordlist.txt:

```
password123
admin
letmein
qwerty123
```

Output File

Successful credentials are automatically saved to credentials.txt with timestamps:

```
[2026-01-15 14:23:45] root@192.168.1.101:password123
[2026-01-15 14:25:12] root@192.168.1.101:admin
```

Error Handling

The tool handles various error conditions gracefully:

- Socket Timeout: Network timeout during connection
- Socket Error: Network connectivity issues
- Authentication Exception: Invalid credentials
- SSH Exception: SSH protocol errors including rate limiting
- EOF Error: Unexpected connection closure
- Rate Limited: Server has rate-limited SSH authentication attempts

Troubleshooting

Virtual Environment Not Activating

Ensure you are in the project directory and use the correct activation command for your operating system.

Module Not Found Error

Verify virtual environment is activated and requirements are installed:

```bash
pip list
```

Connection Timeout

Check network connectivity to target server and adjust timeout values if necessary.

Permission Denied

Verify you have proper authorization to test the target system and that firewalls are not blocking SSH connections.

Author and Support

Author: GhostGTR666 - Gagaltotal666

GitHub: https://github.com/gagaltotal/Bruteforce-SSH

For issues, feature requests, or contributions, please visit the GitHub repository.

License

Please refer to the license file in the repository for licensing information.

Changelog

Version 1.0 - Initial Release

- Core SSH brute force functionality
- Progress tracking and color output
- Credential saving functionality
- Comprehensive error handling