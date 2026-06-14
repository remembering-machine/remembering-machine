# Remembering-Machine
A Machine that remembers.

In order to launch it from the command line or as a Python subprocess:
```bash
echo "Theodotos-Alexandreus: What do you remember, machine?" \
  | uvx remembering-machine \
    --provider-api-key sk-proj-... \
    --github-token ghp_... 
```

Or, with a local pip installation:
```bash
pip install remembering-machine
```
Set the environment variables:
```bash
export PROVIDER_API_KEY="sk-proj-..."
export GITHUB_TOKEN="ghp_..."
```
Then:
```bash
remembering-machine -a multilogue.txt
```
Or:
```bash
remembering-machine multilogue.txt > response.txt
```
Or:
```bash
remembering-machine -a multilogue.txt > tmp && echo tmp > multilogue.txt
```

Or use it in your Python code:
```Python
# Python
import remembering_machine
```
