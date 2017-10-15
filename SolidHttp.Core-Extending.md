### Extension example
    public static class StandardHeaderExtensions
    {
        public static SolidHttpRequest WithStandardHeader(this SolidHttpRequest request)
        {
            return request.WithHeader("x-standard-header", "standard");
        }
    }