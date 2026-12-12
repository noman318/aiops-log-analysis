# AI-Powered Log Analysis

A small Python project for analyzing timestamped system logs. It includes two
different approaches:

- **Rule-based error spike detection** for identifying bursts of `ERROR` logs.
- **Machine-learning anomaly detection** with an Isolation Forest model.

The project uses a sample log dataset and is intended as a simple learning
example for DevOps and AIOps workflows.

## Project files

| File | Purpose |
| --- | --- |
| `simple_log_analysis.py` | Parses logs and detects `ERROR` bursts within 30-second windows. |
| `aiops_log_analysis.py` | Uses Isolation Forest to identify unusual log-level/message-length combinations. |
| `system_logs.txt` | Example log data used by both scripts. |
| `requirements.txt` | Python dependencies required by the project. |

## How it works

### Error spike detection

`simple_log_analysis.py`:

1. Reads `system_logs.txt`.
2. Parses timestamp, severity level, and message.
3. Groups `ERROR` entries into 30-second windows.
4. Reports windows containing more than three errors.
5. Prints the parsed log table for review.

### AI anomaly detection

`aiops_log_analysis.py`:

1. Reads and parses `system_logs.txt`.
2. Converts severity levels to numeric scores:
   `INFO=1`, `WARNING=2`, `ERROR=3`, `CRITICAL=4`.
3. Calculates the length of each log message.
4. Trains an Isolation Forest model on severity and message length.
5. Prints logs classified as anomalies.

The current model uses a contamination rate of `0.1`, meaning it expects
approximately 10% of the sample entries to be anomalous.

## Log format

Each input line must follow this format:

```text
YYYY-MM-DD HH:MM:SS LEVEL Message
```

Example:

```text
2025-03-27 10:00:36 ERROR API request received: POST /order
```

Supported severity labels in the machine-learning script are `INFO`, `WARNING`,
`ERROR`, and `CRITICAL`. Malformed lines are skipped by the analyzers.

## Requirements

- Python 3.8 or newer
- `pandas`
- `scikit-learn`
- `numpy`

## Installation

Clone the repository, enter the project directory, and install dependencies:

```bash
git clone https://github.com/noman318/aiops-log-analysis.git
cd aiops-log-analysis
python -m pip install -r requirements.txt
```

On Windows, use `py` instead of `python` if needed:

```powershell
py -m pip install -r requirements.txt
```

## Usage

Run the scripts from the project root so `system_logs.txt` can be found:

```bash
python simple_log_analysis.py
python aiops_log_analysis.py
```

On Windows:

```powershell
py simple_log_analysis.py
py aiops_log_analysis.py
```

### Example output

The rule-based script reports error bursts like:

```text
Anomaly detected! 4 ERROR logs in 30 seconds at 2025-03-27 10:02:30
```

The Isolation Forest script prints a table containing the detected anomaly
rows, including timestamp, level, message, and anomaly status.

## Using your own logs

Replace `system_logs.txt` with a file using the documented format, or update
the `log_file`/`log_file_path` variable in the selected script. Keep the
timestamp and severity fields in the expected positions.

## Limitations

- Both scripts currently use a hard-coded input filename.
- The anomaly detector uses only severity and message length.
- Isolation Forest output can vary when input data or parameters change.
- The sample dataset is for demonstration, not production monitoring.

## Contributing

Suggestions and improvements are welcome. Fork the repository, create a
feature branch, and open a pull request with a clear description of your
change.

## License

No license has been added yet. Add a license before using this project in a
commercial or publicly distributed product.
