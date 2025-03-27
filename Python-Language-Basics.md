# Virtual Environments

Create environment

    python -m venv venv

    virtualenv myenv

or

    virtualenv .

Active environment (in env's `bin` directory)

    source venv/bin/activate

In Windows (PowerShell)

    venv\Scripts\Activate.ps1

Deactivate environment 

    deactivate

Install packages

    pip install -r requirements.txt