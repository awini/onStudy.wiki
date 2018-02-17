**On tornado** RTMP_SERVER from settings.sets is use to define rtmp server address. All templates, js, handlers which use rtmp server address **MUST** use this setting for unification.

**On nginx** directives on_* use tornado server for AAA. Set up your tornado web server ip on all this directive in rtmp.server.application settings.