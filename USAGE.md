<!-- Start SDK Example Usage [usage] -->
```python
# Synchronous Example
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython


with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:

    res = aegisai_moderation_media_processing_apii_python.system.get_health()

    # Handle response
    print(res)
```

</br>

The same SDK client can also be used to make asychronous requests by importing asyncio.
```python
# Asynchronous Example
import asyncio
from theneo_srhyo_aegisai_moderation_media_processing_apii_python import AegisaiModerationMediaProcessingApiiPython

async def main():

    async with AegisaiModerationMediaProcessingApiiPython() as aegisai_moderation_media_processing_apii_python:

        res = await aegisai_moderation_media_processing_apii_python.system.get_health_async()

        # Handle response
        print(res)

asyncio.run(main())
```
<!-- End SDK Example Usage [usage] -->