# # InstagramPost

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **string** | Instagram URL slug (&#x60;shortcode&#x60;). Path parameter for /instagram/posts/{id}/... endpoints. |
**shortcode** | **string** |  |
**media_id** | **string** |  |
**media_type** | **float** | Source media_type: 1 &#x3D; image, 2 &#x3D; video, 8 &#x3D; carousel |
**product_type** | **string** | Source product_type: &#39;feed&#39; (image/photo), &#39;clips&#39; (reel), &#39;carousel_container&#39;, &#39;igtv&#39;, etc. |
**taken_at** | **float** | Unix-seconds timestamp. |
**caption** | **string** |  |
**accessibility_caption** | **string** |  |
**image_url** | **string** | Largest available preview image (cover, for video/carousel). |
**video_url** | **string** | Highest-quality video URL when applicable; empty string otherwise. |
**like_count** | **float** |  |
**comment_count** | **float** |  |
**play_count** | **float** | Video plays. 0 for non-video media. |
**view_count** | **float** | Reel/video views (separate from plays on IG side). 0 when N/A. |
**is_paid_partnership** | **bool** |  |
**has_audio** | **bool** |  |
**carousel_count** | **float** | Number of carousel items, or 0 if not a carousel. |
**carousel** | [**\Unifapi\\Sdk\Model\InstagramCarouselItem[]**](InstagramCarouselItem.md) | Carousel items when media_type &#x3D;&#x3D;&#x3D; 8; empty array otherwise. |
**user** | [**\Unifapi\\Sdk\Model\InstagramUserPreview**](InstagramUserPreview.md) |  |
**location** | [**\Unifapi\\Sdk\Model\InstagramLocationLite**](InstagramLocationLite.md) |  |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
