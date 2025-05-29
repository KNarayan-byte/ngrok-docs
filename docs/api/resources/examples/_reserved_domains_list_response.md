<!-- Code generated for API Clients. DO NOT EDIT. -->

#### Example Response

```json
{
  "next_page_uri": null,
  "reserved_domains": [
    {
      "acme_challenge_cname_target": null,
      "certificate": null,
      "certificate_management_policy": {
        "authority": "letsencrypt",
        "private_key_type": "ecdsa"
      },
      "certificate_management_status": {
        "provisioning_job": {
          "error_code": null,
          "msg": "Managed certificate provisioning in progress.",
          "retries_at": null,
          "started_at": "2025-05-29T10:06:47Z"
        },
        "renews_at": null
      },
      "cname_target": "4knqktdwka2umyjjc.44wqzlonpujnrqcut.local-ngrok-cname.com",
      "created_at": "2025-05-29T10:06:47Z",
      "description": "Device 0001 Dashboard",
      "domain": "manage-0002.app.example.com",
      "error_redirect_url": null,
      "http_endpoint_configuration": null,
      "https_endpoint_configuration": null,
      "id": "rd_2xlWb1Iok9w4YZ5zpML1RJCOJIa",
      "metadata": "{\"service\": \"dashboard\"}",
      "region": "",
      "uri": "https://api.ngrok.com/reserved_domains/rd_2xlWb1Iok9w4YZ5zpML1RJCOJIa"
    },
    {
      "acme_challenge_cname_target": null,
      "certificate": {
        "id": "cert_2xlWb1dMaVJE2rXsh4U874hEivd",
        "uri": "https://api.ngrok.com/tls_certificates/cert_2xlWb1dMaVJE2rXsh4U874hEivd"
      },
      "certificate_management_policy": null,
      "certificate_management_status": null,
      "cname_target": "2udamkamcl8pjmrff.44wqzlonpujnrqcut.local-ngrok-cname.com",
      "created_at": "2025-05-29T10:06:47Z",
      "domain": "myapp.mydomain.com",
      "error_redirect_url": null,
      "http_endpoint_configuration": null,
      "https_endpoint_configuration": null,
      "id": "rd_2xlWawZzeKEcfC5NApLGAUul3yk",
      "region": "",
      "uri": "https://api.ngrok.com/reserved_domains/rd_2xlWawZzeKEcfC5NApLGAUul3yk"
    }
  ],
  "uri": "https://api.ngrok.com/reserved_domains"
}
```
