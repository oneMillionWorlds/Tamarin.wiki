Because Tamarin uses some LWJGL dependencies as does jMonkeyEngine it's important they use the same version. This table documents the versions of Tamarin that work with the versions of jMonkeyEngine

| Tamarin Version | jMonkeyEngine Version | LWJGL version (provided by JME) | Notes                                 |
|-----------------|----------------|---------------|---------------------------------------|
| 2.0-2.5.0       | 3.5.1-3.6.1    | 3.3.1         | 3.6.1 tested, other versions presumed |
| 2.6-2.7         | 3.7.0          | 3.3.3         |                       |
| 2.8-3.1         | 3.8.0-3.9.0    | 3.3.6         |                       |
| 3.2 (planned)   | 3.10.0 (planned)| 3.4.1         |                       | Moved to EGL binding only (as ANGLE brings EGL to windows)