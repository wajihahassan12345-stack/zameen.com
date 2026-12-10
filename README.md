import os
from google.colab import userdata

# --- User Configuration ---
GITHUB_USERNAME = "your-github-username"       # Change to your GitHub Username
GITHUB_REPO = "islamabad-rent-predictor"       # Change to your desired Repository Name
USER_EMAIL = "your-email@example.com"          # Change to your GitHub email
# ---------------------------

try:
    # Securely retrieve the Token from Colab Secrets
    GITHUB_TOKEN = userdata.get('GITHUB_TOKEN')
except Exception:
    raise ValueError("Please configure GITHUB_TOKEN in your notebook Secrets (🔑) panel!")

# Configure Git identity
!git config --global user.name "{GITHUB_USERNAME}"
!git config --global user.email "{USER_EMAIL}"

# Initialize local git repository
!git init

# Create a basic .gitignore to avoid uploading the huge 9MB raw CSV data
with open(".gitignore", "w") as f:
    f.write("*.csv\n*.csv.csv\n.ipynb_checkpoints/\n")
print(".gitignore created successfully!")

# Add files to the commit staging area
!git add rent_model.json .gitignore

# Attempt to add this notebook file if saved to disk
notebook_name = [f for f in os.listdir('.') if f.endswith('.ipynb')]
if notebook_name:
    print(f"Staging notebook: {notebook_name[0]}")
    !git add "{notebook_name[0]}"

!git commit -m "Initial commit: Islamabad Rawalpindi Rent Predictor App"

# Set the remote URL using your Personal Access Token (PAT) for authentication
remote_url = f"https://{GITHUB_USERNAME}:{GITHUB_TOKEN}@github.com/{GITHUB_USERNAME}/{GITHUB_REPO}.git"
!git remote remove origin 2>/dev/null || true
!git remote add origin {remote_url}
!git branch -M main

print("\nPushing repository to GitHub...")
!git push -u origin main
