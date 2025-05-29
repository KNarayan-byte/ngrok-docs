<!-- Code generated for API Clients. DO NOT EDIT. -->

#### Example Response

```json
{
  "next_page_uri": null,
  "tls_edges": [
    {
      "backend": null,
      "created_at": "2025-05-29T10:07:13Z",
      "description": "acme tls edge",
      "hostports": [
        "example.com:443"
      ],
      "id": "edgtls_2xlWeGiAR3D3Re3zJKHLyW8pjJY",
      "ip_restriction": null,
      "metadata": "{\"environment\": \"staging\"}",
      "mutual_tls": null,
      "policy": null,
      "tls_termination": null,
      "traffic_policy": null,
      "uri": "https://api.ngrok.com/edges/tls/edgtls_2xlWeGiAR3D3Re3zJKHLyW8pjJY"
    },
    {
      "backend": {
        "backend": {
          "id": "bkdhr_2xlWczWk2jVuXTgMgIFMMLlQxNg",
          "uri": "https://api.ngrok.com/backends/http_response/bkdhr_2xlWczWk2jVuXTgMgIFMMLlQxNg"
        },
        "enabled": true
      },
      "created_at": "2025-05-29T10:07:03Z",
      "description": "acme tls edge",
      "hostports": [
        "endpoint-example2.com:443"
      ],
      "id": "edgtls_2xlWcyQIy1RjcPXsf3A3WyE9sQC",
      "ip_restriction": null,
      "mutual_tls": null,
      "policy": null,
      "tls_termination": null,
      "traffic_policy": null,
      "uri": "https://api.ngrok.com/edges/tls/edgtls_2xlWcyQIy1RjcPXsf3A3WyE9sQC"
    }
  ],
  "uri": "https://api.ngrok.com/edges/tls"
}
```
