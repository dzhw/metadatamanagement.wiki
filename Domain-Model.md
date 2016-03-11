# Domain Model
## Overview
The following picture models the relationships and attributes of the domain objects which are managed by our system.
![Domain Model](images/domain-model.png)

## Validation
Before saving an object of the domain model it is validated by our backend. This section describes the validation rules for each attribute of each object.

For Strings and I18nStrings the following abbreviations restrict the max length (number of characters):
- **SMALL**: 32 characters
- **MEDIUM**: 128 characters
- **LARGE**: 2048 characters (2KB)
- **X-LARGE**: 1 MB

### DataAcquisitionProject
| Attributes |      Validation Rules      |
|------------|:--------------------------:|
| id         | Mandatory, Max Length SMALL, Alphanumeric (with German Umlauts and ß)                           |
| surveySeries | Max Length MEDIUM |
| panelName | Max Length MEDIUM |

#### Release
| Attributes |      Validation Rules      |
|------------|:--------------------------:|
| version    | Mandatory, Max Length SMALL, Numeric + "."
| doi | Max Length MEDIUM |
| date | Mandatory |
| notes | Max Max Length LARGE |

### Survey
| Attributes |      Validation Rules      |
|------------|:--------------------------:|
| id         | Mandatory, Max Length MEDIUM, Alphanumeric (with German Umlauts and ß) + "-", Pattern (DataAcquisitionProjectId + "-" + "sy" + Number)                          |
| title | Length MEDIUM |
| fieldPeriod | Mandatory, start before end |

### DataSet
| Attributes |      Validation Rules      |
|------------|:--------------------------:|
| id         | Mandatory, Max Length MEDIUM, Alphanumeric (with German Umlauts and ß) + "-", Pattern (DataAcquisitionProjectId + "-" + "ds" + Number)                          |
| description | Max Length LARGE |
