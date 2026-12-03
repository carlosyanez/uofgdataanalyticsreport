# uofgdataanalyticsreport

An R Markdown template for University of Glasgow Data Analytics reports and assignments, using the Google Roboto font.

## Installation

Install the development version from GitHub:

```r
# install.packages("remotes")
remotes::install_github("carlosyanez/uofgdataanalyticsreport")
```

The package is also available from r-universe:

```r
options(repos = c(
  carlosyanez = "https://carlosyanez.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))

install.packages("uofgdataanalyticsreport")
```

## Usage

Create a new report from RStudio by selecting **File > New File > R Markdown... > From Template**, then choose the University of Glasgow Data Analytics template.

A detailed usage guide is available at:

https://carlosyanez.github.io/uofgdataanalyticsreport/articles/howto.html

## Example

A rendered example PDF is available in [`example/Example.pdf`](example/Example.pdf).

## Issues and contributions

Please open an issue if you encounter a problem, have an enhancement idea, or want to collaborate.

## Credits and disclaimer

This template uses [`{indiedown}`](https://cynkra.github.io/indiedown/index.html).

University of Glasgow images and logos remain the property of the University of Glasgow. They are included solely for creating University of Glasgow reports and assignments.
