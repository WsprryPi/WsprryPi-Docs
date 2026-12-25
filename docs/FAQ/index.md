(faq-and-known-errors)=
# FAQ and Known Errors

Use this page for installer errors, WSPR-15 support, GPIO signal quality, and filtering. If an installed station cannot save settings, start, or run its schedule, see [Configuration Troubleshooting](../Advanced_Operations/configuration_troubleshooting.md).

```{toctree}
:maxdepth: 1
:hidden:

GPIO Band Capabilities and Signal Quality <why_12m_looks_noisy>
Low-Pass Filter Requirements <lowpass-filter-justification>
```

- {ref}`Install error: bash syntax error near unexpected token (less-than) <install-error-bash-line-1-syntax-error-near-unexpected-token->`
- {ref}`Install error: curl 404 (requested URL returned error 404) <or-curl-22-the-requested-url-returned-error-404>`
- {ref}`WSPR-15 Support <wspr-15-support>`
- {ref}`GPIO Band Capabilities and Signal Quality <why_12m_looks_noisy>`
- {ref}`Low Pass Filter Requirements <lpf-justification>`

(install-error-bash-line-1-syntax-error-near-unexpected-token-)=
## Install Error ``bash: line 1: syntax error near unexpected token `<'``

(or-curl-22-the-requested-url-returned-error-404)=
## or `curl: (22) The requested URL returned error: 404`

Stop if the installer returns HTML, a login page, or a missing file. Check network access and use the [current station instructions](../Install/index.md#install-wsprrypi). Do not pipe an error page into a shell or switch branches to bypass a failed download.

(wspr-15-support)=
## WSPR-15 Support

WsprryPi supports the standard two-minute WSPR protocol. WSPR-15 is not supported.

(why-12m-looks-noisy-on-the-raspberry-pi)=
## GPIO Band Capabilities and Signal Quality

See: [GPIO Band Capabilities and Signal Quality](why_12m_looks_noisy.md)

(lpf-justification)=
## Low Pass Filter Requirements

See: [Low Pass Filter Requirements](lowpass-filter-justification.md)
