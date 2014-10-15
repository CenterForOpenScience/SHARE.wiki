How to Install Existing Harvesters Outside of ScrAPI
=====

Harvesters written for the SHARE project will ultimately be run through scrAPI - or SHARE core. However, if you'd like to install one on your own machine see how it works and make it better, follow these steps! 

1. Fork the harvester you'd like to install on GitHub, clone it to your local machine, and go into that directory.
  - See the [GitHub help page on forking](https://help.github.com/articles/fork-a-repo) for detailed instructions.
  
2. Using a new [virtual enviornment](http://virtualenv.readthedocs.org/en/latest/virtualenv.html), install the requirements for your harvester using  
  `pip install -r requirements.txt`

    If you'll be doing development and would like to use the scrAPI linter, run:  
    `pip install -r dev-requirements.txt`

3. Run the main harvester using
  `python consumer.py`

  
That's it! Feel free to change consumer.py to better suit your needs. 

  