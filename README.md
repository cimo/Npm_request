# Npm_request
Npm package, request api. Light, fast and secure.
Writed with native Typescript code and no dependencies are used.

## Pack
1. npm run build
2. Copy the file "/build/package_name-x.x.x.tgz" in the project root folder.
3. In the "package.json" file insert: "@cimo/package_name": "file:package_name-x.x.x.tgz"

## Publish
1. npm run build
2. npm login --auth-type=legacy
3. npm publish --auth-type=legacy --access public

## Installation
1. Link for npm package -> https://www.npmjs.com/package/@cimo/request

## Reset
1. Delete this from the root:
    - dist
    - node_modules
    - package-lock.json

## Client
- Client.ts
```
...

import { Cr } from "@cimo/request/dist/src/Main.js";

...

const cr = new Cr("https://localhost");

cr.setRequestInterceptor((config) => {
    //...

    return {
        ...config,
        headers: {
            ...config.headers,
            "Accept-Language": "en,ja;q=0.9"
        }
    };
});

cr.setResponseInterceptor((response) => {
    // ...

    if (response.ok) {
        // Success
    } else {
        // Fail
    }

    return response;
});

...

const data = {
    token_api: "abc123",
    name: "test",
};

cr.post("/test_post_json",
        {
            headers: {
                "Content-Type": "application/json"
            }
        },
        data
    )
    .then((data) => {
        // Response
    })
    .catch((error: Error) => {
        // Error
    });

...

const formData = new FormData();
formData.append("token_api", "abc123");
formData.append("name", "test");
// In case of file upload, just delete the headers content-type parameter.

cr.post("/test_post_form-data",
        {
            headers: {
                "Content-Type": "multipart/form-data"
            }
        },
        formData
    )
    .then((data) => {
        // Response
    })
    .catch((error: Error) => {
        // Error
    });

...

cr.get("/test_get", {})
    .then((data) => {
        // Response
    })
    .catch((error: Error) => {
        if (error.cause === 401) {
            // Unauthorized
        }
    });

// put, delete, patch

...

const data = {
    name: "test",
};

cr.stream("/test_stream",
        {
            headers: {
                "Content-Type": "application/json"
            }
        },
        data
    )
    .then(async (reader) => {
        const decoder = new TextDecoder("utf-8");
        let buffer = "";

        while (true) {
            const { value, done } = await reader.read();

            ...

            buffer += decoder.decode(value, { stream: true });
            const lineList = buffer.split(/\r?\n/);
            buffer = lineList.pop() as string;

            ...
        }
    });

...
```
