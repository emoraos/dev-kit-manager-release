# MQTT interface overview

The EmoraOS Dev Kit Manager Python SDK connects through a broker to a running Manager. The exported `finnox.app.access/1` access file provides the broker address, deployment identifier and credentials.

Let `R = finnox/v1/{gateway_id}` and `D` be the complete device ID returned by the directory.

| SDK entry point | Manager MQTT interface | Access |
| --- | --- | --- |
| `Client(access_file)` | `R/sys/health`, QoS 1, retained | Viewer or Operator |
| `devices()` and `device(uid).refresh()` | `inventory.snapshot`, `inventory.page`, `inventory.release`, `device.state` | Viewer or Operator |
| `subscribe_stream(D, "radar.iq", capture_id)` | `R/dev/{D}/radar/radar.iq/stream/{capture_id}/json`, schema `finnox.cap.radar.iq.sample/1` | Viewer or Operator |
| `subscribe_stream(D, "radar.vitals")` | `R/dev/{D}/radar/radar.vitals/stream/+/json`, schema `finnox.cap.radar.vitals.sample/1` | Viewer or Operator |
| `led.control()` and `control.release()` | `led.control` on the current tracked writer lease | Operator |
| `control.frame(rgb)` | `R/dev/{D}/led/led.frame/input/operator/json`, schema `finnox.cap.led.frame/1` | Operator |

Requests use `R/sys/requests/{scope}/{operation}` and `finnox.device.request/1`. Responses use `R/sys/responses/{scope}/{request_id}` and `finnox.device.response/1`. Both use QoS 1 without retention. Continuous streams use QoS 0 without retention.

Select devices using the complete hardware UID and current instance. Broker ACLs and the Manager directory control access. On timeout or an unknown command outcome, check the original request identifier and response. Match output status separately from frame publication.
