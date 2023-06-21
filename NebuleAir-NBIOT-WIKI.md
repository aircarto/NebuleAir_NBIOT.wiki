Welcome to the NebuleAir_NBIOT wiki!

Le capteur NebuleAir peut utiliser le module de communication SARA-R4 pour envoyer la data sur le réseau mobile.

En communication mobile il peut soit envoyer un JSON avec la data ou des bytes.

# JSON communication

Le JSON prend ce format:
```json
{
  "software_version": "NebuleAir-V2-042023",
  "sensordatavalues": [
    {
      "value_type": "NPM_P0",
      "value": "5.05"
    },
    {
      "value_type": "NPM_P1",
      "value": "9.55"
    },
    {
      "value_type": "NPM_P2",
      "value": "6.00"
    },
    {
      "value_type": "NPM_N1",
      "value": "74.50"
    },
    {
      "value_type": "NPM_N10",
      "value": "75.50"
    },
    {
      "value_type": "NPM_N25",
      "value": "75.00"
    },
    {
      "value_type": "samples",
      "value": "119559"
    },
    {
      "value_type": "min_micro",
      "value": "976"
    },
    {
      "value_type": "max_micro",
      "value": "443028"
    },
    {
      "value_type": "interval",
      "value": "120000"
    },
    {
      "value_type": "signal_wifi",
      "value": "-45"
    },
    {
      "value_type": "signal_nbiot",
      "value": "19"
    },
    {
      "value_type": "rgpd",
      "value": "0"
    }
  ]
}
```
# Bytes communication

La communication en bytes prends ce format:

Headers:

```
Connection:close
Signalnbiot:18
Content-Length:36
Content-Type:application/octet-stream
Host:data.nebuleair.fr:80
User-Agent:UBLOX-HttpClient V2.0^
```

Qf////8ALABMAD796P3o/ej///+A//////8A
Raw Data type:
[21-Jun-2023 13:01:55 Europe/Paris] string
[21-Jun-2023 13:01:55 Europe/Paris] Hex Values:
[21-Jun-2023 13:01:55 Europe/Paris] A :0
[21-Jun-2023 13:01:55 Europe/Paris] B :15
[21-Jun-2023 13:01:55 Europe/Paris] C :0




