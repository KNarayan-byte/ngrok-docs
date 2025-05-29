<!-- Code generated for API Clients. DO NOT EDIT. -->

#### Example Response

```json
{
  "event_subscriptions": [
    {
      "created_at": "2025-05-29T10:07:09Z",
      "description": "ip policy creations",
      "destinations": [
        {
          "id": "ed_2xlWdizk4JUyUOKC0gLOOEP1Tq7",
          "uri": "https://api.ngrok.com/event_destinations/ed_2xlWdizk4JUyUOKC0gLOOEP1Tq7"
        }
      ],
      "id": "esb_2xlWdjoRRysmysu72sm3aezEXbr",
      "metadata": "{\"environment\": \"staging\"}",
      "sources": [
        {
          "type": "ip_policy_created.v0",
          "uri": "https://api.ngrok.com/event_subscriptions/esb_2xlWdjoRRysmysu72sm3aezEXbr/sources/ip_policy_created.v0"
        }
      ],
      "uri": "https://api.ngrok.com/event_subscriptions/esb_2xlWdjoRRysmysu72sm3aezEXbr"
    }
  ],
  "next_page_uri": null,
  "uri": "https://api.ngrok.com/event_subscriptions"
}
```
