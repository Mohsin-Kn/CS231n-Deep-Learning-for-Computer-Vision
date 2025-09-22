
## Assignment Setup Guide

### 1. Create and Activate Environment

#### Option A: Using Conda (recommended)
```bash
conda create -n cs231n python=3.7
conda activate cs231n

```

#### Option B: Using Python venv

```bash
python3.7 -m venv ~/cs231n
source ~/cs231n/bin/activate

```

> Run `which python` after activation to confirm the correct environment.

----------

### 2. Install Dependencies

```bash
cd assignment1
pip install -r requirements.txt

```

----------

### 3. Notes

-   Always activate your environment before working:
    
    -   Conda → `conda activate cs231n`
        
    -   venv → `source ~/cs231n/bin/activate`
        
-   Deactivate with `conda deactivate` or `deactivate`.
    
