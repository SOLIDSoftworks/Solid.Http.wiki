### Extension example
    public static class StandardHeaderExample
    {
        public static SolidHttpRequest AddStandardHeader(this SolidHttpRequest request)
        {
            return request.WithHeader("x-standard-header", "standard");
        }
    }