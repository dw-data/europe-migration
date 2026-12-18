# From asylum rules to citizenship: How Europe has changed for migrants

Since the large-scale arrival of migrants in 2015, Europe's humanitarian response seems to have given way to a growing emphasis on regaining control over migration. Where, if anywhere, does a welcoming approach to refugees still exist on the continent?

**Read the full story:** English

* *Idea, writing:* Emmy Sasipornkarn

* *Data analysis and visualization:* Gianna-Carina Grün, Emmy Sasipornkarn

* *Fact checking:* Eva Lopez

* *Editing:* Gianna-Carina Grün, Milan Gagnon

## Data sources

The analysis primarily uses publicly available data from Eurostat. For the United Kingdom, supplementary data was obtained from national official sources, particularly for the period following Brexit in 2020.

**Note:** More recent data points may be available for certain datasets; these were not included in the analysis where their inclusion would compromise comparability across data sources. 

The datasets used are listed below.

| Description | Data code | Source | Period | Link |
| :--- | :--- | :--- | :--- | :--- |
| Population on 1 January | `tps00001`| Eurostat | 2015-2024 | [Source](https://ec.europa.eu/eurostat/databrowser/view/tps00001/default/table?lang=en&category=t_demo.t_demo_pop) 
| Population without the citizenship of the reporting country | `tps00157` | Eurostat  | 2015-2024 | [Source](https://ec.europa.eu/eurostat/databrowser/view/tps00157/default/table?lang=en&category=t_demo.t_demo_pop) |
| Acquisition of citizenship | `tps00024` | Eurostat | 2015-2024 | [Source](https://ec.europa.eu/eurostat/databrowser/view/tps00024/default/table?lang=en&category=t_migr.t_migr_cit.t_migr_acqn) |
| Asylum applicants by type, citizenship, age and sex - annual aggregated data | `migr_asyappctza` | Eurostat | 2015-2025 | [Source](https://ec.europa.eu/eurostat/databrowser/view/migr_asyappctza/default/table?lang=en&category=migr.migr_asy.migr_asyapp) |
| First instance decisions on applications by type of decision, citizenship, age and sex - quarterly data | `migr_asydcfstq` | Eurostat | 2015 Q1-2026 Q3 | [Source](https://ec.europa.eu/eurostat/databrowser/view/migr_asydcfstq/default/table?lang=en&category=migr.migr_asy.migr_asydec)
| Decisions granting temporary protection by citizenship, age and sex - quarterly data | `migr_asytpfm` | Eurostat | TBD | [Source](https://ec.europa.eu/eurostat/databrowser/product/view/migr_asytpfm?category=migr.migr_asy.migr_asytp) |
| UK citizenship detailed datasets, year ending March 2026 | | UK Home Office | 2020 | [Source](https://assets.publishing.service.gov.uk/media/6a2927cd3b15d05a7ce3200a/citizenship-datasets-mar-2026.xlsx)
| Population of the UK by country of birth and nationality: individual country data | | UK Office for National Statistics | 2020 | [Source](https://www.ons.gov.uk/file?uri=/peoplepopulationandcommunity/populationandmigration/internationalmigration/datasets/populationoftheunitedkingdombycountryofbirthandnationalityunderlyingdatasheets/january2020todecember2020/underlyingdatasheetsforpopulationbycountryofbirthandnationalityjan20todec20.xls)

## Data choices

* **Data availability and comparability:** More recent data points may be available for certain datasets; however, these were not included where doing so would compromise comparability across datasets or countries. For example, at the time of data collection, Eurostat's Population on 1 January dataset already included data for 2026, but the analysis uses data up to 2024.

* **Use of quarterly data:** Eurostat's *First instance decisions on applications by type of decision, citizenship, age and sex – quarterly data* was used instead of the corresponding annual aggregated dataset, as the quarterly data is updated more frequently and therefore provides more up-to-date information.

* **Limited time coverage for UK naturalization rates:** The analysis of naturalization rates for the United Kingdom is limited to 2020, as the dataset [Population of the UK by country of birth and nationality: individual country data](https://www.ons.gov.uk/peoplepopulationandcommunity/populationandmigration/internationalmigration/datasets/populationoftheunitedkingdombycountryofbirthandnationalityunderlyingdatasheets) only provides data up to the period July 2020 to June 2021. The analysis uses the January 2020 to December 2020 edition of the dataset. <br/><br/>**Note:** The dataset was subsequently discontinued, making it impossible to calculate comparable rates for later years.

## Data analysis
* Data analysis on **first-instance asylum decisions** can be found in [this Jupyter notebook](Asylum-Approval-Rates.ipynb). <br/><br/> Although data are available until Q3 2026, data until Q2 were used, as Spain reported a break in the time series for the last quarter. For countries excluded from the analysis, see the notebook. <br/><br/> As Ukrainian citizens make up more than 99% of Extra-EU citizens protected under the EU Temporary Protection Directive (TPD), figures for only this nationality were added to the asylum data. <br/><br/> On the question whether one person could appear in both, Eurostat responded *"In principle, the person would appear only in one of the datasets. In practice, it can happen that in the same reference period, a Ukrainian national first gets temporary protection and later applies for asylum. In this case, the same person can appear in both datasets in that reference period."* This is an ambiguity we do not account for in our analysis. Since the rate never exceeds 100%, we at least do not have any hints mathematically that a person could be counted twice.

* Data analysis on **citizenships granted** can be found in [this Jupyter notebook](EU_Migration_Citizenship.ipynb). <br/><br/> Note that it was written on Google Colab, so to run it on your local machine, some slight syntax adjustments might be necessary in the first part reading in the UK data. <br/><br/> For transparency: it was written with the help of an LLM and later reviewed by humans to ensure it does what it is supposed to do. <br/><br/> Before visualizing, the data for citizenships granted per 1K foreign residents per country were filtered to include only countries with more than 10K asylum decisions between 2015 and 2026, to focus on those countries with a high stock of asylum applicants.
