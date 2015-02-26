How to Install Existing Harvesters Outside of ScrAPI
=====

Harvesters written for the SHARE project will ultimately be run through scrAPI - or SHARE core. If you'd like to install scrapi on your own machine and run a few of the harvesters, follow these steps!

1. Fork [scrAPI](https://github.com/fabianvf/scrapi) on GitHub, clone it to your local machine, and go into that directory.
  - See the [GitHub help page on forking](https://help.github.com/articles/fork-a-repo) for detailed instructions.
  
2. Using a new [virtual environment](http://virtualenv.readthedocs.org/en/latest/virtualenv.html), install the requirements for scrapi using  
  `pip install -r requirements.txt`

    If you'll be doing development and would like to use the scrAPI linter, run:  
    `pip install -r dev-requirements.txt`

3. Run all of the harvesters at once by running    
  `invoke consumers`    
...or run a specific consumer by running   
  `invoke consumer [harvester name here]`

If you'd like to run a harvester with a certain number of days back, run  
  `invoke consumer [harvester name here] --days=[number of days back]`

See the [list of provider names](https://github.com/CenterForOpenScience/SHARE/wiki/Provider-Names) or see the [names of the current providers](https://github.com/fabianvf/scrapi/tree/develop/scrapi/consumers) in scrapi for examples of harvesters you can invoke.
