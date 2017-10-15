### Extension examples
    public static class StandardHeaderExtensions
    {
        public static SolidHttpRequest WithStandardHeader(this SolidHttpRequest request)
        {
            return request.WithHeader("x-standard-header", "standard");
        }

        public static SolidHttpRequest WithBearerToken(this SolidHttpRequest request, string token)
        {
            return request.WithHeader("Authorization", $"Bearer {token}");
        }
    }