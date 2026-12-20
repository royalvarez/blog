+++
title = 'Caching Pattern'
date = 2026-12-17T03:56:58-06:00
author = "\nRoy Alvarez"
tags = ["go", "caching", "api", "performance", "system design"]
Toc = true
draft = false
+++

## What is Caching
Caching is the process of storing data so that when requesting the data again, it can be retrieved quickly.

For example, your browser has a browsing cache. When revisiting your favorite dead forums,the cache layer will be searched, and if the website has been visited in some time interval then a cache hit will retrieve the website.This will skip any extra overhead caused by the DNS search.

Alternatively, if the website has not been visited for a long period of time, then a cache miss would occur and the extra overhead is called upon.

Lets make some api requests to a factitious server.

###  API Request
`./internal/foodapi/chinese_get.go`

```go
package foodapi

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
)

func (c *Client) GetChinese(foodName string) (foodInfo, error) {
	url := baseURL + foodName

	req, err := http.NewRequest("GET", url, nil)
	if err != nil {
		return foodInfo{}, err
	}

	resp, err := c.httpClient.Do(req)
	if err != nil {
		return foodInfo{}, err
	}

	defer resp.Body.Close()

	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return foodInfo{}, fmt.Errorf("Unexpected Status: %s", resp.status)
	}

	dat, err := io.ReadAll(resp.Body)
	if err != nil {
		return foodInfo{}, err
	}

	var food foodInfo
	if err := json.Unmarshal(dat, &food); err != nil {
		return foodInfo{}, err
	}

	return food, nil
}
```

All this does is make an api request, retrieve the response, and deserialize the data into raw bytes with the io Reader- this makes the data accessible to us in  memory. It then unmarshals the raw bytes into food which is a foodInfo type.

### Cache Pattern
`./internal/foodcache/cache.go`

```go
package foodcache

type Cache struct {
	cache map[string]cacheEntry
}

type cacheEntry {
	value: []byte
}

func NewCache() *Cache {
	return &Cache{
		cache: make(map[string]cacheEntry),
	}
}

func (c *Cache) Add(key string, val []string) {
	c.cache[key] = cacheEntry {
		value: val,
	}
}

func (c *Cache) Get(key string) ([]byte, err) {
	 val, ok := c.cache[key]
	return val.value, 
    ok
}
```

This is a bare bones cache design. It never deletes old entries, and thus the memory could build up and cause performance hits. Note that when we create the cache, we return a pointer to it so that the cache object is reused across the program. Also keep in mind that the :Get function retrieves the raw bytes, not the cacheEntry type.

#### Implement the Cache
`./internal/foodapi/chinese_get.go`

```go
package foodapi

import (
	"encoding/json"
	"fmt"
	"io"
	"net/http"
)

func (c *Client) GetChinese(foodName string) (foodInfo, error) {
	url := baseURL + foodName

    if value, ok := c.cache.Get(url); ok {
        var food foodInfo

        if err := json.Unmarshal(value, &food); err != nil {
            return foodInfo{}, err
        }
        return food, nil
    }

	req, err := http.NewRequest("GET", url, nil)
	if err != nil {
		return foodInfo{}, err
	}

	resp, err := c.httpClient.Do(req)
	if err != nil {
		return foodInfo{}, err
	}

	defer resp.Body.Close()

	if resp.StatusCode < 200 || resp.StatusCode >= 300 {
		return foodInfo{}, fmt.Errorf("Unexpected Status: %s", resp.status)
	}

	dat, err := io.ReadAll(resp.Body)
	if err != nil {
		return foodInfo{}, err
	}

	var food foodInfo
	if err := json.Unmarshal(dat, &food); err != nil {
		return foodInfo{}, err
	}

    c.cache.Add(url, dat)

	return food, nil
}
```

And tada! A basic cache is now integrated into our factitious system.

To briefly mention the client method reciever,it handles all the settings for our http client and keeps track of  the cache.