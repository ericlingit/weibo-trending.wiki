This page documents the various API endpoints gathered from inspecting Weibo's mobile website `https://m.weibo.cn`.

# Front page trending posts

A request to this API endpoint is observed: `https://m.weibo.cn/api/container/getIndex?containerid=102803&openApp=0`

![Screenshot of content API request](https://user-images.githubusercontent.com/25865675/204209619-01b2f693-5c21-4d4b-9c86-7690d92db1c0.png)

Its response looks like this:

![Screenshot of content API response](https://user-images.githubusercontent.com/25865675/204209718-c7640d1c-7739-4d9f-aed1-72b55319db9f.png)

The response is a nested JSON object. We're interested in the items in `data`'s `cards` array.

Each *card* contains a `mblog` (microblog) object that encapsulates the content as well as metadata about the content.

One call to the API returns ten cards. When the device viewport scrolls toward the bottom of the page, the API is called again to fetch 10 more posts.

weibo-trending extracts the following fields from `mblog`:
- `text`: post text; can contain HTML tags when a video stream is included
- `id`: post ID (str)
- `url`: link to the post
- `user`: the poster
- `pics`: the URLs to the images included in this post (array of objects)
- `created_at`: post date (str)
- `source`: the device the post is submitted from

In addition, the following `user` fields are also extracted:
- `id`: user ID (int)
- `profile_url`: link to user profile
- `screen_name`: screen name
- `gender`: `"f"` for female, `"m"` for male. Weibo does not provide codes for those who are non-binary
- `followers_count`: the str number of followers in units of 10,000. For example: `"433.8万"` (4,338,000).

Note that repeated calls sometimes return posts that have been returned before.



# Full text

Sometimes only a snippet of the full text is returned. A snippet ends with an anchor tag enclosing the word "全文", and links to the full post:

![weibo-read-more-btn](https://user-images.githubusercontent.com/25865675/204212465-9c99dd26-f5f8-4b05-90f4-7e665a6c6126.png)

When a user clicks on "全文", a request is sent to `https://m.weibo.cn/statuses/extend?id=xxxxxxxxxxxxxxxx` where `id=` is the post ID. Its response looks like this:

![weibo-read-more-full-response](https://user-images.githubusercontent.com/25865675/204211741-10539303-c47a-4ff7-86c6-d669108883f0.png)



# Comments

Comments are fetched when you click on a post. They're fetched from this endpoint: `https://m.weibo.cn/comments/hotflow?id=xxxxxxxxxxxxxxxx&mid=xxxxxxxxxxxxxxxx&max_id_type=0`. `id=` and `mid=` both refer to the post ID.

Its response looks like this:

![comment-response](https://user-images.githubusercontent.com/25865675/204214563-0ebc5844-9fd8-488a-ad47-13038743b975.png)

Each response returns 20 comments. Each comment is nested in `data(object)/data(array)/(objects)`.

A comment with no replies has `"comment": false` attribute.

A comment with replies has `"comment": [{...}, {...}, ...]` attribute. Each object in the list has the same structure as the parent comment. Example:

```json
{
    "created_at": "Mon Nov 28 07:24:52 +0800 2022",
    "id": "4840679924304188",
    // snip
    "comments": [
        {
            "created_at": "Mon Nov 28 07:27:04 +0800 2022",
            "id": "4840680479000694",
            "rootid": "4840679924304188",
            "rootidstr": "4840679924304188",
            "floor_number": 0,
            "text": "您说的对",
            "disable_reply": 0,
            "is_mblog_author": true,
            "restrictOperate": 0,
            "source": "来自北京",
            "comment_badge": [
                {
                    "pic_url": "https://h5.sinaimg.cn/upload/1007/25/2019/05/17/feed_icon_poster_identity133low.png",
                    "name": "blogger",
                    "length": 1.33,
                    "actionlog": {
                        "act_code": "3671",
                        "ext": "status:author"
                    },
                    "scheme": "https://kefu.weibo.com/faqdetail?id=20848"
                }
            ],
            "user": {
                // snip
            },
            "mid": "4840680479000694",
            "readtimetype": "comment",
            "gid": 4840680479000694,
            "match_ai_play_picture": false,
            "shouldShowColon": 1,
            "bid": "Mh4hFBLuu"
        },
        {
            "created_at": "Mon Nov 28 12:40:44 +0800 2022",
            "id": "4840759419732493",
            "rootid": "4840679924304188",
            "rootidstr": "4840679924304188",
            "floor_number": 0,
            "text": "您的这条评论真可笑👎",
            "disable_reply": 0,
            "restrictOperate": 0,
            "source": "来自北京",
            "user": {
                // snip
            },
            "mid": "4840759419732493",
            "readtimetype": "comment",
            "gid": 4840759419732493,
            "match_ai_play_picture": false,
            "shouldShowColon": 1,
            "bid": "Mh6kZEPRH"
        }
    ],
    // snip
},
```

A comment with embedded images has a `"pic": {...}` attribute. Example:

```json
"pic": {
    "pid": "86e789e9gy1h8itvd2h7gj21400u0wmf",
    "url": "https://wx4.sinaimg.cn/orj360/86e789e9gy1h8itvd2h7gj21400u0wmf.jpg",
    "size": "orj360",
    "geo": {
        "width": 360,
        "height": 270,
        "croped": false
    },
    "large": {
        "size": "large",
        "url": "https://wx4.sinaimg.cn/large/86e789e9gy1h8itvd2h7gj21400u0wmf.jpg",
        "geo": {
            "width": "1440",
            "height": "1080",
            "croped": false
        }
    }
},
```