# DevGuild.AspNetCore.Services.Mail.AmazonSes

Provides implementation for Amazon SES email provider that uses Amazon SES API to send email messages.

## Adding provider

To add Amazon SES email provider, add following chained call after **AddMail**:

```csharp
.AddAmazonSes()
```

## Configuration

The Amazon SES email provider has the following options:

- **Region** - Amazon region that supports Amazon SES service.
- **AccessKey** - Access key.
- **SecretKey** - Secret access key.

**Example**:

```json
"Mail": {
    "System": {
        "Type": "AmazonSes",
        "Sender": "sender@example.com",
        "Options": {
            "Region": "us-east-1",
            "AccessKey": "XXXXXXXXXXXXXXXXXXXX",
            "SecretKey": "YYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYYY"
        }
    }
}
```