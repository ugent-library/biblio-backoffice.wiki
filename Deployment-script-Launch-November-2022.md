# Deployment script Launch November 2022

Context about infrastructure and interface on https://github.com/ugent-library/biblio-backend/wiki/Roadmap

| Timing | Job | Context | Issue | Status |
| - | - | - | - | - |
| 15-10-2022 <br> &mdash; <br> 20-10-2022 | **Message in old Biblio interface** | Communication to frequent users | https://github.com/ugent-library/biblio-backend/issues/713 | `Done` |
| DDMMYYYY <br> &mdash; <br> DDMMYYYY | **Embargo cronjobs** | Switch access level for records | | `Todo` |
| DDMMYYYY <br> &mdash; <br> DDMMYYYY | **Front-office downloads strategy** | Make sure we communicate about downtime, find a solution with LibreCat or a plan C to keep downloads working. | | `Todo` |
| 15-11-2022 <br> &mdash; <br> 15-11-2022 | GISMO export | Maak export records in oude en nieuwe back-office: wijzigingen en uitwisselingstrategie te bepalen | | `Todo` |
| DDMMYYYY <br> &mdash; <br> DDMMYYYY | _Placeholder message_ | _Placeholder context_ | | `Placeholder` |

## Configuration

### File downloads

backoffice env:
```
BIBLIO_BACKEND_IP_RANGES="157.193.0.0/16,172.16.0.0/12,193.191.136.194,80.200.243.137,193.191.170.2,193.190.183.242,193.191.128.18,194.78.28.200,194.78.28.201,194.78.28.202,194.78.28.203,194.78.28.204,194.78.28.205"
```

frontoffice Apache directive: 
```
RewriteRule ^/publication/([0-9]+)/file/([0-9]+)(\..+)?$ https://backoffice.ugent.be/download/$1/$2 [L,PT]
```