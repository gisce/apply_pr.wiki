## USAGE
```bash
$> status_pr --help
Usage: status_pr [OPTIONS]

Options:
  --deploy-id TEXT                Deploy id to mark
  --status [success|error|failure]
                                  Status to set  [default: success]
  --owner TEXT                    GitHub owner name  [default: gisce]
  --repository TEXT               GitHub repository name  [default: erp]
  --help                          Show this message and exit.
```

**NOTE: _The Deploy ID required for this command to work may be copied from [apply_pr command](https://github.com/gisce/apply_pr/wiki/Apply-a-Pull-Request), or from an API call (check [get_deploys](https://github.com/gisce/apply_pr/blob/master/apply_pr/fabfile.py#L345) from fabric script on this repository)._**
