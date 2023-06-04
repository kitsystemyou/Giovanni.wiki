Need: env value of `GOOGLE_APPLICATION_CREDENTIALS`

```go
package main

import (
	"context"
	"fmt"
	"os"

	"log"

	vision "cloud.google.com/go/vision/apiv1"
)

// uploadFile uploads an object.
func main() {
	object := "test.jpeg"
	ctx := context.Background()

	client, err := vision.NewImageAnnotatorClient(ctx)
	if err != nil {
			log.Print(err)
	}

	f, err := os.Open(object)
	if err != nil {
			log.Print(err)
	}
	defer f.Close()

	image, err := vision.NewImageFromReader(f)
	if err != nil {
			log.Print(err)
	}
	annotations, err := client.DetectTexts(ctx, image, nil, 10)
	if err != nil {
			log.Print(err)
	}
	log.Print(annotations[0])
	log.Print(len(annotations))

	if len(annotations) == 0 {
			fmt.Fprintln(f, "No text found.")
	} else {
			fmt.Fprintln(f, "Text:")
			for _, annotation := range annotations {
					fmt.Fprintf(f, "%q\n", annotation.Description)
			}
	}
}
```


If GCF, use this trigger
```json
{
    "bucket": "giovanni-storage",
    "name": "test.jpeg",
    "metageneration": "some-metageneration",
    "timeCreated": "0",
    "updated": "0"
}
```
