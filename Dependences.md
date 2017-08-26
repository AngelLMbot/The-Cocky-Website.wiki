### Git installation
`$ sudo apt-get install git`

### Python-LXML installation
`$ sudo apt-get install python-lxml`

### Selenium installation
`$ sudo pip install selenium`

### Beautiful Soup 4 installation
`$ sudo pip install bs4`

### Geckodriver installation

`$ wget https://github.com/mozilla/geckodriver/releases/download/v0.18.0/geckodriver-v0.18.0-arm7hf.tar.gz`

`$ tar -xzvf geckodriver-v0.18.0-arm7hf.tar.gz`

`$ mv geckodriver /usr/local/bin/`

### GitHub SSH keys
[Adding a new SSH key to your GitHub account](https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/) 

### Cloning GitHub's repo
`$ git clone git@github.com:YourUser/The-Cocky-Website.git`

### Execution
`$ python CockyWeb.py`

### Cron Execution
`$ crontab -e`
Add at the end of the file:

`0,15,30,45 * * * * python CockyWebRepoPATH/CockyWeb.py`
