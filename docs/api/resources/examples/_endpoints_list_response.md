<!-- Code generated for API Clients. DO NOT EDIT. -->

#### Example Response

```json
{
  "endpoints": [
    {
      "bindings": [
        "public"
      ],
      "created_at": "2025-05-29T10:07:08Z",
      "description": "sample cloud endpoint",
      "domain": {
        "id": "rd_2xlWczfAX8ACd0Am3l6AKmUzvWn",
        "uri": "https://api.ngrok.com/reserved_domains/rd_2xlWczfAX8ACd0Am3l6AKmUzvWn"
      },
      "hostport": "endpoint-example2.com:443",
      "id": "ep_2xlWdfJYdNMwXsvwmKEe9lt5FF4",
      "metadata": "{\"environment\": \"staging\"}",
      "pooling_enabled": false,
      "proto": "https",
      "public_url": "https://endpoint-example2.com",
      "traffic_policy": "{\"on_http_request\":[{\"actions\":[{\"type\":\"deny\",\"config\":{\"status_code\":404}}]}]}",
      "type": "cloud",
      "updated_at": "2025-05-29T10:07:08Z",
      "uri": "https://api.ngrok.com/endpoints/ep_2xlWdfJYdNMwXsvwmKEe9lt5FF4",
      "url": "https://endpoint-example2.com"
    },
    {
      "bindings": [
        "public"
      ],
      "created_at": "2025-05-29T10:07:06Z",
      "hostport": "5d915eda178d.ngrok.paid:443",
      "id": "ep_2xlWdN2Ji3EJpzaplXCU1n8L0LN",
      "name": "command_line",
      "pooling_enabled": false,
      "principal": {
        "id": "usr_2xlWanlpQheXODek0sjNrNzLBwv",
        "uri": ""
      },
      "proto": "https",
      "public_url": "https://5d915eda178d.ngrok.paid",
      "tunnel": {
        "id": "tn_2xlWdN2Ji3EJpzaplXCU1n8L0LN",
        "uri": "https://api.ngrok.com/tunnels/tn_2xlWdN2Ji3EJpzaplXCU1n8L0LN"
      },
      "tunnel_session": {
        "id": "ts_2xlWdLSK6ywbgEi4CAhtiAwnYp8",
        "uri": "https://api.ngrok.com/tunnel_sessions/ts_2xlWdLSK6ywbgEi4CAhtiAwnYp8"
      },
      "type": "ephemeral",
      "updated_at": "2025-05-29T10:07:06Z",
      "upstream_url": "http://localhost:80",
      "url": "https://5d915eda178d.ngrok.paid"
    },
    {
      "bindings": [
        "public"
      ],
      "created_at": "2025-05-29T10:07:03Z",
      "domain": {
        "id": "rd_2xlWczfAX8ACd0Am3l6AKmUzvWn",
        "uri": "https://api.ngrok.com/reserved_domains/rd_2xlWczfAX8ACd0Am3l6AKmUzvWn"
      },
      "edge": {
        "id": "edgtls_2xlWcyQIy1RjcPXsf3A3WyE9sQC",
        "uri": "https://api.ngrok.com/edges/tls/edgtls_2xlWcyQIy1RjcPXsf3A3WyE9sQC"
      },
      "hostport": "endpoint-example2.com:443",
      "id": "ep_2xlWd1PvyIvmez5ui2JdqkPtx5L",
      "pooling_enabled": false,
      "proto": "tls",
      "public_url": "tls://endpoint-example2.com",
      "type": "edge",
      "updated_at": "2025-05-29T10:07:03Z"
    }
  ],
  "next_page_uri": null,
  "uri": "https://api.ngrok.com/endpoints"
}
```
