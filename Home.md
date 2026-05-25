<div align="left">
  <img src="https://github.com/Katsugachi/Pace-Lite-1.0/blob/main/pace.jpg" alt="Pace 1.0" width="55%">
</div>
<br>

## Brief
Pace 1.0 is a drag-and-drop lite local agentic terminal designed to run entirely offline on your local machine. It is powered by the ultra-lightweight Gemma 3 1B Instruct model, offering a local development agent with a command-line interface and a terminal user experience.

Currently, Pace 1.0 Lite is the stable version, offering higher intelligence, internet capability and general user usage. <br><br>

Pace Agentic is lower in intelligence, can be highly unstable but possesses agentic capabilities, can manage files, edit and create files, organising the folder that Pace is in.
<br><br>
By placing the Pace scripts into any directory, the agent gains direct, safe, and autonomous access to view, edit, write, and interact with the local codebase inside that folder. Warning: Pace is unstable and may not work as expected. For stable builds use `dev-pace.py` (thoroughly tested)
<br><br>
Official Pace Repository URL: https://github.com/Katsugachi/Pace-1.0<br>
Official Stable Pace Lite: https://github.com/Katsugachi/Pace-Lite-1.0
<br><br>
_p.s.a: It is important that although Pace is well tested, you should keep it in a folder securely in case something goes wrong. Pace is only AI and can make mistakes, including altering files and potentially breaking out of containment. It is recommended you deny it when it tries to run shell scripts_<br><br>
smarter version of pace but only for text (non agent) for developers and stable model can be found at `dev-pace.py`
## Quickstart: Download Pace.py and run it 
For Pace Lite, download all the files, throw them in a folder and run your corresponding pace file (windows or mac) to get started, ensure you are connected to home wifi and it should start automatically download Gemma 3 1B, and then from then on it should automatically load from memory (one time download, 750mb ish). <br><br>
You can also download Pace + Pace.sh for mac or Pace.bat for windows which you can directly double click to run and launch Pace as long as they are in the same folder<br>
Optional: Run via terminal to see errors:
```python
python dev-pace.py
```
In the unlikely case an error might occur, switch to python 3.12 or install python 3.12 and then run the following in powershell:
```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip setuptools wheel
python dev-pace.py
```

## Why You Should Use Pace

### Complete Data Privacy
Pace runs completely locally. The LLM (Gemma 3 1B Instruct) is downloaded directly to your machine and runs within an offline Python runtime. Your proprietary code, confidential files, and search queries are never uploaded to any third-party cloud or API.

### Ultra-Lightweight Footprint
The Gemma 3 1B GGUF model requires only ~750 MB of storage and runs perfectly on standard consumer CPUs. It utilizes less than 500 MB of RAM, making it incredibly fast and efficient even on ultra-portable laptops without a dedicated GPU.

### Zero-Configuration Portability
Pace behaves as a drag-and-drop agent. You do not need complex global installations, environment variables, API keys, or configurations. Simply copy the files into any project folder, run the launcher, and you have an instant AI partner.

### Smart Tool Orchestration
Unlike basic chat wrappers, Pace is a fully autonomous agent loop. It uses structured tool tags to:
* Inspect project file structures.
* Open and read files.
* Create new codebases and folder assets.
* Safely edit files using precise search-and-replace blocks.
* Execute local shell commands (always asking for explicit user authorization first).

---

## How It Works

When you drop Pace into a directory and execute it, the script initiates a automated bootstrapping cycle:

### 1. The Environment Setup
Pace checks if the required execution framework (`llama-cpp-python`) is installed. If missing, it uses standard package managers to fetch a optimized precompiled CPU wheel directly to avoid compile-time dependencies.

### 2. Local Workspace Isolation
Pace creates a hidden subdirectory named `.pace_agent` inside the folder where it was launched. All system configurations, downloaded GGUF models, and runtime files are kept isolated inside this hidden folder, keeping your main directory clean.

### 3. High-Speed Model Retrieval
If the Gemma 3 1B model is not already present in `.pace_agent`, the script automatically fetches the `gemma-3-1B-it-Q4_K_M.gguf` file via an optimized CDN path from Hugging Face. This download is a one-time operation and includes an interactive terminal progress bar.

### 4. Agent Tool Loop
The main program initializes the Gemma 3 model with custom agentic instructions. When you give the agent a prompt, it enters an autonomous loop:
* It analyzes your request.
* It selects the appropriate XML-based tool command (such as `<list_files/>`, `<read_file>`, `<write_file>`, `<edit_file>`, or `<run_command>`).
* The Python runtime intercepts these tags, executes the action directly on your local system, and feeds the results back to the LLM.
* The model evaluates the result and either performs more edits or presents the final resolution back to you.

---

## File Structure

The project contains three files:

* **`Pace.py`** - The primary Python 3 engine containing model downloading routines, agent tool loops, terminal styling, and local file operations.
* **`Pace.sh`** - A bash wrapper for Linux and macOS environments that sets up a local environment and launches the core script.
* **`Pace.bat`** - A batch command script for Windows users enabling launch via a double-click.

---

## How to Use It

### Installation and Launch

#### Linux and macOS
1. Move `Pace.py` and `Pace.sh` to the directory containing the files you want to work on.
2. Open a terminal in that folder.
3. Make the launcher executable:
   ```bash
   chmod +x Pace.sh
   ```
4. Run the script:
   ```bash
   ./Pace.sh
   ```

#### Windows
1. Move `Pace.py` and `Pace.bat` into your target directory.
2. Double-click `Pace.bat` or execute it from the command line:
   ```cmd
   Pace.bat
   ```

### Interacting with the Agent

Once initialized, you are presented with a terminal prompt mimicking Claude Code:

```text
pace:your-current-folder >
```

You can write natural language instructions. Here are some examples:

#### Analyzing a codebase
```text
pace:my-project > Can you list the files in here and explain what this program does?
```

#### Writing new code
```text
pace:my-project > Create a python script called app.py that sets up a lightweight web server.
```

#### Modifying existing code
```text
pace:my-project > Edit app.py to change the host binding port from 5000 to 8080.
```

#### Running commands and tests
```text
pace:my-project > Run python -m unittest to verify my test cases.
```
*(Note: Run commands will always present a confirmation prompt: `Do you want to run this command? (y/n):` to ensure you maintain strict authority over what runs on your hardware).*

#### Exiting the session
To exit, simply type:
```text
exit
```
or
```text
quit
```
