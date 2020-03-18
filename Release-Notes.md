## 0.2.0

## Features / Enhancements

- Add support for collecting CPU usage for SystemRule and add `stat.system.collectIntervalMs` config item
- Add dubbo-go adapter module ([#60](https://github.com/alibaba/sentinel-golang/pull/60))
- Add basic error `Tracer` API ([#65](https://github.com/alibaba/sentinel-golang/pull/65), [#96](https://github.com/alibaba/sentinel-golang/pull/96))
- Add basic abstraction for data-source extension ([#73](https://github.com/alibaba/sentinel-golang/pull/73))
- Unify general configuration and logging configuration ([#56](https://github.com/alibaba/sentinel-golang/pull/56))
- Add integration module for Gin web framework ([#82](https://github.com/alibaba/sentinel-golang/pull/82))
- Add integration module for gRPC-go ([#81](https://github.com/alibaba/sentinel-golang/pull/81))
- Add refreshable file data-source implementation ([#86](https://github.com/alibaba/sentinel-golang/pull/86))

## Bug fixes

- Fix bugs in reading logic of MetricLogSearcher