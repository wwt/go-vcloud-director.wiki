## Fork changes

- [Adds context.Context to all functions](https://github.com/vmware/go-vcloud-director/pull/365) so we can implement graceful server shutdown even if for example a vApp Template is being instantiated.
- [Fixes vApp Instantiation](https://github.com/vmware/go-vcloud-director/pull/361) which has been broken for a long time.
- [Adds missing fields](https://github.com/vmware/go-vcloud-director/issues/367) in the `QueryResultVappTemplateType` type