# Setting up SSH Keys for GitHub on Windows

By HackHubAfrica – Nov 18, 2024

Setting up an SSH key for GitHub on Windows is a simple process that involves generating an SSH key, adding it to the SSH agent, and linking it to your GitHub account. Here’s a step-by-step guide:

# 1. Check for Existing SSH Keys

Open a terminal (PowerShell, Git Bash, or Command Prompt) and run:

```sh
	ls ~/.ssh
```

If there are files like id_rsa and id_rsa.pub, you already have an SSH key. If not, proceed to the next step.

# 2. Generate a New SSH Key

Run the following command in your terminal:

```sh
ssh-keygen -t ed25519 -C "your_email@example.com"
```

Replace your_email@example.com with your GitHub email address.

If your system doesn’t support ed25519, use RSA instead:
```sh
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

You’ll be prompted:

To save the file: Press Enter to save to the default location (~/.ssh/id_ed25519)

For a passphrase: Enter one for extra security or leave it empty.

# 3. Start the SSH Agent
On Windows:
In Git Bash:
```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```
In PowerShell:

Start the SSH agent:

```sh
Start-Service ssh-agent
```
Add your SSH key:

```sh
ssh-add C:\Users\YourUsername\.ssh\id_ed25519
```

Replace YourUsername with your actual Windows username.

On Linux:

```sh
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
```

If you're using a Linux desktop environment, the SSH agent may already be running. You can skip the first command if you see output like Agent pid XXXX.

# 4. Add the SSH Key to Your GitHub Account

View your public key:

```sh
Get-Content C:\Users\YourUsername\.ssh\id_ed25519.pub
```
```sh
cat /home/YourUsername/.ssh/id_ed25519.pub 
```
Then:

Log in to GitHub
.

Go to Settings > SSH and GPG keys.

Click New SSH Key.

Paste the public key into the "Key" field.

Add a title and click Add SSH Key.

# 5. Test the Connection

Run the following command to verify your SSH setup:

```sh
ssh -T git@github.com
```

If successful, you’ll see:

Hi username! You've successfully authenticated, but GitHub does not provide shell access.

# 6. Configure Git to Use SSH (Optional)

To ensure Git uses SSH instead of HTTPS:
```sh		
git config --global user.name "Your Name"
git config --global user.email "your_email@example.com"
git config --global url."git@github.com:".insteadOf "https://github.com/"
```
Done! 🎉

You're all set to use GitHub over SSH on Windows or Linux.

Tags: #SSH #Git #GitHub #Encryption #SourceControl

