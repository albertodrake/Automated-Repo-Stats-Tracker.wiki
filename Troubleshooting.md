# Troubleshooting

### Error: `empty string is not a valid pathspec` or `exit code 128`
If you see this error in your GitHub Actions log, it means the bot is trying to commit a file that hasn't been properly defined in that specific step. 

**The Fix:** Make sure your `git add` and `git commit` commands are inside the exact same `run:` block as the variables that define your file path.