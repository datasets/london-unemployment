<a className="gh-badge" href="https://datahub.io/core/london-unemployment"><img src="https://badgen.net/badge/icon/View%20on%20datahub.io/orange?icon=https://datahub.io/datahub-cube-badge-icon.svg&label&scale=1.25" alt="badge" /></a>

About 320,000 Londoners were unemployed in the three months to October 2026, 6.2% of the workforce, down from 7.9% in the three months to January but up from 4.5% before the pandemic. Monthly unemployment totals and rates for London since 2009, from the ONS Labour Force Survey via the London Datastore.

Scraped from the [London Datastore](https://data.london.gov.uk/).


### Data
 Is given in data folder. It represents the number and rate of unemployed people in the three months ending in each month.

### Preparation

You will need Python 3.6 or greater and dataflows library to run the script

To update the data run the process script locally:

```
# Install dataflows
pip install -r scripts/requirements.txt

# Run the script
python scripts/london_unemployment.py
```

### License

Open Government Licence


> You are encouraged to use and re-use the Information that is available under this licence freely and flexibly, with only a few conditions.
Using Information under this licence
>Use of copyright and database right material expressly made available under this licence (the 'Information') indicates your acceptance of the terms and conditions below.
> The Licensor grants you a worldwide, royalty-free, perpetual, non-exclusive licence to use the Information subject to the conditions below.
> This licence does not affect your freedom under fair dealing or fair use or any other copyright or database right exceptions and limitations.

You may find further information [here](http://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/)
