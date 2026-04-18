# Command Injection

## Definition
Command Injection is a vulnerability where user input is executed as a system command on the server.

## Why it is Dangerous
- Execute arbitrary commands
- Read sensitive files
- Gain reverse shell
- Full system compromise

## Basic Example (PHP)
system("touch /tmp/" . $_GET['filename'] . ".pdf");

## Vulnerability
User input is directly used without sanitization.

## Payload Example
filename=test; whoami

## Execution
touch /tmp/test.pdf; whoami

## Common Operators
;      → Execute next command
&&     → Execute if previous succeeds
||     → Execute if previous fails
|      → Pipe output

## Detection
Try injecting:
127.0.0.1; whoami

If extra output appears → vulnerable

## Useful Commands
whoami
id
uname -a
ls
pwd
cat /etc/passwd

## NodeJS Example
exec(`touch /tmp/${req.query.filename}.txt`)

## Prevention
- Input validation
- Use escapeshellarg()
- Avoid direct command execution
- Use safe APIs

## Attack Flow
1. Find input field
2. Inject payload
3. Confirm execution
4. Gain shell
5. Privilege escalation
