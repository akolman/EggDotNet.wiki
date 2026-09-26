The EGG specification provides support for filenames encoded using non-Unicode codepages.  On netframework, non-standard codepages were loaded by default.  In NET this is no longer case, and non-standard codepages must be manually added.  If EggDotNet parses a filename which uses a codepage not loaded during runtime a UnsupportedLocaleException exception will be thrown.  To fix, callers should invoke:

Encoding.RegisterProvider(CodePagesEncodingProvider.Instance);

prior to processing, in order to load non-standard codepages.