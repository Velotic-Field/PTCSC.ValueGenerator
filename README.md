# PTCSC.ValueGenerator

This ThingWorx developer tool writes simulated values to device properties on a timer. Use it to test services, mashups, and historical charts on a development instance.

[Release v1.0.0](https://github.com/Velotic-Field/PTCSC.ValueGenerator/releases/tag/v1.0.0) · [User manual](https://github.com/Velotic-Field/PTCSC.ValueGenerator/releases/download/v1.0.0/PTCSC.ValueGenerator_UserManual_V1.0.0.docx)

## Requirements

The manual documents ThingWorx 9.5.0 and PTC Common Building Blocks and Solution Framework 1.2.1 b03. Install the PTC base building blocks first. Assign a Value Stream to the test Thing or its template and enable logging on the property if you want to query historical values.

## Install and try a simulation

1. Import `PTCSC.ValueGenerator_V1.0.0.xml` and then `PTCSC.ValueGeneratorImpl_V1.0.0.xml` using Composer.
2. Open `PTCSC.ValueGenerator.AddConfig_MU` and select the target Thing, Thing Template, or Thing Shape.
3. Choose a test property, a minimum and maximum value, and an update interval. For example, generate values between 20 and 120 every 10 seconds for a numeric property on a test Thing.
4. Choose **AddConfig**. Check the property's current value in Composer or use `QueryPropertyHistory` for a logged property with a Value Stream.

To pause all simulations, use **Change Timer Status**. To remove an individual configuration, select it and use **Delete Config**.

## Authors

- Bogdan Baranga, requirements and architecture
- Stefan Neagu, solution consulting

<!-- VELOTIC-LEGAL-START (INTERIM) -->
### Disclaimer
This sample code is not a Velotic product, is not supported by Velotic, and has not been reviewed for security. Velotic will not accept support cases for it and has no obligation to maintain, update or fix it. It was written for specific product versions at a specific point in time and may not work with other versions. You assume all risk of using it, including security risk.

### License
MIT License

Copyright (c) 2026 InnovatePro Management USA LLC d/b/a Velotic

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
<!-- VELOTIC-LEGAL-END -->
