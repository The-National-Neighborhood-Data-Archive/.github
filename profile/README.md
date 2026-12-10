<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/The-National-Neighborhood-Data-Archive/.github/main/profile/assets/nanda-logo-horizontal-dark.png">
    <img src="https://raw.githubusercontent.com/The-National-Neighborhood-Data-Archive/.github/main/profile/assets/nanda-logo-horizontal.png" alt="NaNDA logo: a line-art skyline of houses, a tree, and a barn beside the NaNDA wordmark" width="520">
  </picture>
</p>

# National Neighborhood Data Archive (NaNDA)

NaNDA publishes free, citable measures of the physical, economic, demographic, and social environment for neighborhoods across the United States. Datasets cover topics such as socioeconomic disadvantage, healthcare, housing, broadband, parks, public transit, and voter registration, at spatial scales including census tract, ZIP Code Tabulation Area (ZCTA), county, and census block group, with coverage back to 1981. NaNDA is produced by the Social Environment and Health program at the University of Michigan's [Institute for Social Research](https://isr.umich.edu/).

## Start here

| If you want to... | Go to |
| --- | --- |
| Download a dataset | The [NaNDA series at ICPSR](https://www.icpsr.umich.edu/sites/icpsr/view/collections/1920). Datasets are not stored on GitHub. |
| Browse datasets by topic | The [data catalog on the NaNDA website](https://nanda.isr.umich.edu/data/) |
| See every published dataset in one table, with authors, years, geographies, and citations | The [NaNDA dataset inventory](https://the-national-neighborhood-data-archive.github.io/usage-metrics/inventory.html) |
| Find which datasets include a variable | The [NaNDA variable search](https://the-national-neighborhood-data-archive.github.io/usage-metrics/variables.html) |
| See how often each dataset is downloaded and cited | The [NaNDA usage dashboard](https://the-national-neighborhood-data-archive.github.io/usage-metrics/) |
| Learn to find NaNDA data and link it to your own study data | The [GSA 2026 NaNDA workshop materials](#workshop-materials), below |
| See the code behind the datasets | The [repositories](#repositories) listed below |
| Ask a question | [Contact NaNDA](#contact-nanda), below |

## Repositories

| Repository | What it is | Useful if you... |
| --- | --- | --- |
| [data-curation-templates](https://github.com/The-National-Neighborhood-Data-Archive/data-curation-templates) | The Stata templates behind every NaNDA dataset, covering the three curation stages: validate, turnover, and publish. Set up as a template repository, so you can generate your own copy without forking. MIT license. | run a data archive or research lab and want a tested curation workflow |
| [NETS-Data-Curation](https://github.com/The-National-Neighborhood-Data-Archive/NETS-Data-Curation) | Stata template for building neighborhood-level business counts from the National Establishment Time Series (NETS) database, by industry category, for 2010 and 2020 census tracts and ZCTAs. Requires your own licensed NETS data. MIT license. | hold a NETS license and want to build business-count measures the way NaNDA does |
| [usage-metrics](https://github.com/The-National-Neighborhood-Data-Archive/usage-metrics) | Monthly automated collection of downloads and citations for every NaNDA dataset from ICPSR and openICPSR. Also builds the public usage dashboard, dataset inventory, and variable search linked above. Python, MIT license. | want to see how NaNDA data are being used, or track usage for your own ICPSR series |
| [2022-tract-crosswalk](https://github.com/The-National-Neighborhood-Data-Archive/2022-tract-crosswalk) | A crosswalk for Connecticut's 2022 shift from eight counties to nine planning regions, forked from the [CT Data Collaborative](https://github.com/CT-Data-Collaborative/2022-tract-crosswalk). | link NaNDA Tract20 datasets to post-2022 Connecticut data |
| [essential-workers](https://github.com/The-National-Neighborhood-Data-Archive/essential-workers) | Archived. R code for an analysis built on the NaNDA Essential Workers dataset, kept as a worked example of the data in use. | want to see NaNDA data applied in a complete analysis |

Internal tooling and documentation conventions live in private repositories.

## Workshop materials

Materials from "Using Neighborhood Data in Aging Research," a NaNDA workshop in the Gerontological Society of America (GSA) 2026 Online Workshop Series, presented October 7, 2026.

| Repository | What it is | Website |
| --- | --- | --- |
| [GSA_Neighborhood-Data-in-Aging-Research_2026](https://github.com/The-National-Neighborhood-Data-Archive/GSA_Neighborhood-Data-in-Aging-Research_2026) | Workshop agenda, slides (as accessible web pages, PowerPoint, and PDF), and the beginner breakout handout. | [Workshop slides and agenda](https://the-national-neighborhood-data-archive.github.io/GSA_Neighborhood-Data-in-Aging-Research_2026/) |
| [GSA_Intermediate_2026](https://github.com/The-National-Neighborhood-Data-Archive/GSA_Intermediate_2026) | Intermediate breakout, "Linking NaNDA With Your Data": a worked notebook in R, Stata, and Python that links NaNDA measures to a synthetic study dataset by ZCTA or census tract. MIT license. | [Linking NaNDA With Your Data notebook](https://the-national-neighborhood-data-archive.github.io/GSA_Intermediate_2026/) |

## Citing NaNDA data

Every NaNDA dataset has its own DOI and recommended citation, listed on its ICPSR study page. If you use a dataset in your work, please cite that dataset rather than this organization or its repositories. Citations are how NaNDA shows funders that the data are used, so each one matters.

## Contact NaNDA

- Questions about a dataset: [nandahelp@umich.edu](mailto:nandahelp@umich.edu)
- Other inquiries, such as workshop requests: [nanda-admin@umich.edu](mailto:nanda-admin@umich.edu)
- Monthly office hours on Zoom: dates and sign-up on the [NaNDA contact page](https://nanda.isr.umich.edu/contact-us/)
- Answers to common questions: [NaNDA FAQ](https://nanda.isr.umich.edu/faqs/)
- Follow NaNDA on [LinkedIn](https://www.linkedin.com/company/um-nanda/), [Bluesky](https://bsky.app/profile/umnanda.bsky.social), [Instagram](https://www.instagram.com/um_nanda/), and [Threads](https://www.threads.com/@um_nanda)

## Funding

NaNDA is supported by the National Institutes of Health: the National Institute on Aging (NIA R01AG109115), and the National Institute of Nursing Research with the National Institute on Minority Health and Health Disparities (NINR/NIMHD U01NR020556).
