# OpenAPIClient-php

Unified, AI-friendly API for public-data providers. Single source of truth for the UnifAPI gateway — consumed by docs (Fumadocs), the marketing site, and downstream SDK generators.

For more information, please visit [https://unifapi.com](https://unifapi.com).

## Installation & Usage

### Requirements

PHP 7.4 and later.
Should also work with PHP 8.0.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure Bearer authorization: bearerAuth
$config = Unifapi\\Sdk\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Unifapi\\Sdk\Api\BrowserApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$browser_html_request = new \Unifapi\\Sdk\Model\BrowserHtmlRequest(); // \Unifapi\\Sdk\Model\BrowserHtmlRequest

try {
    $result = $apiInstance->browserHtmlPost($browser_html_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrowserApi->browserHtmlPost: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api.unifapi.com*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*BrowserApi* | [**browserHtmlPost**](docs/Api/BrowserApi.md#browserhtmlpost) | **POST** /browser/html | Render a page to HTML
*BrowserApi* | [**browserLinksPost**](docs/Api/BrowserApi.md#browserlinkspost) | **POST** /browser/links | Extract links from a page
*BrowserApi* | [**browserMarkdownPost**](docs/Api/BrowserApi.md#browsermarkdownpost) | **POST** /browser/markdown | Render a page to Markdown
*BrowserApi* | [**browserScreenshotPost**](docs/Api/BrowserApi.md#browserscreenshotpost) | **POST** /browser/screenshot | Capture a page screenshot
*EventsApi* | [**eventsSearchPost**](docs/Api/EventsApi.md#eventssearchpost) | **POST** /events/search | Search Events
*GeoApi* | [**geoKeywordsSearchVolumePost**](docs/Api/GeoApi.md#geokeywordssearchvolumepost) | **POST** /geo/keywords/search-volume | Get AI search volume for keywords
*GeoApi* | [**geoMentionsAggregatedMetricsPost**](docs/Api/GeoApi.md#geomentionsaggregatedmetricspost) | **POST** /geo/mentions/aggregated-metrics | Aggregate LLM mention metrics by dimension
*GeoApi* | [**geoMentionsCrossAggregatedMetricsPost**](docs/Api/GeoApi.md#geomentionscrossaggregatedmetricspost) | **POST** /geo/mentions/cross-aggregated-metrics | Compare LLM mentions across labeled groups
*GeoApi* | [**geoMentionsSearchPost**](docs/Api/GeoApi.md#geomentionssearchpost) | **POST** /geo/mentions/search | Search LLM mentions of a domain or keyword
*GeoApi* | [**geoMentionsTopDomainsPost**](docs/Api/GeoApi.md#geomentionstopdomainspost) | **POST** /geo/mentions/top-domains | List domains most cited in LLM answers
*GeoApi* | [**geoMentionsTopPagesPost**](docs/Api/GeoApi.md#geomentionstoppagespost) | **POST** /geo/mentions/top-pages | List pages most cited in LLM answers
*GeoApi* | [**geoSerpPost**](docs/Api/GeoApi.md#geoserppost) | **POST** /geo/serp | Search AI Mode generative results
*HackerNewsApi* | [**hackerNewsItemsIdGet**](docs/Api/HackerNewsApi.md#hackernewsitemsidget) | **GET** /hacker-news/items/{id} | Get Hacker News item by ID
*HackerNewsApi* | [**hackerNewsMaxItemGet**](docs/Api/HackerNewsApi.md#hackernewsmaxitemget) | **GET** /hacker-news/max-item | Get largest Hacker News item ID
*HackerNewsApi* | [**hackerNewsStoriesFeedGet**](docs/Api/HackerNewsApi.md#hackernewsstoriesfeedget) | **GET** /hacker-news/stories/{feed} | List Hacker News story IDs
*HackerNewsApi* | [**hackerNewsStoriesFeedItemsGet**](docs/Api/HackerNewsApi.md#hackernewsstoriesfeeditemsget) | **GET** /hacker-news/stories/{feed}/items | List Hacker News story items
*HackerNewsApi* | [**hackerNewsUpdatesGet**](docs/Api/HackerNewsApi.md#hackernewsupdatesget) | **GET** /hacker-news/updates | Get changed Hacker News items and profiles
*HackerNewsApi* | [**hackerNewsUsersIdGet**](docs/Api/HackerNewsApi.md#hackernewsusersidget) | **GET** /hacker-news/users/{id} | Get Hacker News user by ID
*HotelsApi* | [**hotelsInfoPost**](docs/Api/HotelsApi.md#hotelsinfopost) | **POST** /hotels/info | Get Hotels detail
*HotelsApi* | [**hotelsSearchPost**](docs/Api/HotelsApi.md#hotelssearchpost) | **POST** /hotels/search | Search Hotels
*InstagramApi* | [**instagramExploreGet**](docs/Api/InstagramApi.md#instagramexploreget) | **GET** /instagram/explore | Browse Instagram&#39;s Explore feed
*InstagramApi* | [**instagramLocationsIdGet**](docs/Api/InstagramApi.md#instagramlocationsidget) | **GET** /instagram/locations/{id} | Get an Instagram location by id
*InstagramApi* | [**instagramLocationsIdNearbyGet**](docs/Api/InstagramApi.md#instagramlocationsidnearbyget) | **GET** /instagram/locations/{id}/nearby | List Instagram locations geographically near a given location
*InstagramApi* | [**instagramLocationsIdPostsGet**](docs/Api/InstagramApi.md#instagramlocationsidpostsget) | **GET** /instagram/locations/{id}/posts | List posts tagged with an Instagram location
*InstagramApi* | [**instagramPostsShortcodeCommentsCommentIdRepliesGet**](docs/Api/InstagramApi.md#instagrampostsshortcodecommentscommentidrepliesget) | **GET** /instagram/posts/{shortcode}/comments/{commentId}/replies | List replies to an Instagram comment
*InstagramApi* | [**instagramPostsShortcodeCommentsGet**](docs/Api/InstagramApi.md#instagrampostsshortcodecommentsget) | **GET** /instagram/posts/{shortcode}/comments | List comments on an Instagram post
*InstagramApi* | [**instagramPostsShortcodeGet**](docs/Api/InstagramApi.md#instagrampostsshortcodeget) | **GET** /instagram/posts/{shortcode} | Get an Instagram post (photo / video / carousel / reel) by shortcode
*InstagramApi* | [**instagramReelsRecommendedGet**](docs/Api/InstagramApi.md#instagramreelsrecommendedget) | **GET** /instagram/reels/recommended | Browse Instagram&#39;s recommended Reels feed
*InstagramApi* | [**instagramResolveMediaIdGet**](docs/Api/InstagramApi.md#instagramresolvemediaidget) | **GET** /instagram/resolve/media-id | Convert an Instagram post shortcode into its numeric media_id
*InstagramApi* | [**instagramResolveShortcodeFromMediaGet**](docs/Api/InstagramApi.md#instagramresolveshortcodefrommediaget) | **GET** /instagram/resolve/shortcode-from-media | Convert an Instagram numeric media_id into its shortcode
*InstagramApi* | [**instagramResolveShortcodeGet**](docs/Api/InstagramApi.md#instagramresolveshortcodeget) | **GET** /instagram/resolve/shortcode | Extract a post shortcode from an Instagram URL
*InstagramApi* | [**instagramResolveUserIdGet**](docs/Api/InstagramApi.md#instagramresolveuseridget) | **GET** /instagram/resolve/user-id | Convert an Instagram username into its numeric user_id (pk)
*InstagramApi* | [**instagramSearchGet**](docs/Api/InstagramApi.md#instagramsearchget) | **GET** /instagram/search | Cross-type Instagram search (posts/reels)
*InstagramApi* | [**instagramUsersUsernameFollowersGet**](docs/Api/InstagramApi.md#instagramusersusernamefollowersget) | **GET** /instagram/users/{username}/followers | List followers of an Instagram user
*InstagramApi* | [**instagramUsersUsernameFollowingGet**](docs/Api/InstagramApi.md#instagramusersusernamefollowingget) | **GET** /instagram/users/{username}/following | List accounts an Instagram user follows
*InstagramApi* | [**instagramUsersUsernameFormerUsernamesGet**](docs/Api/InstagramApi.md#instagramusersusernameformerusernamesget) | **GET** /instagram/users/{username}/former-usernames | List former usernames for an Instagram user
*InstagramApi* | [**instagramUsersUsernameGet**](docs/Api/InstagramApi.md#instagramusersusernameget) | **GET** /instagram/users/{username} | Get an Instagram user profile by username
*InstagramApi* | [**instagramUsersUsernameHighlightsGet**](docs/Api/InstagramApi.md#instagramusersusernamehighlightsget) | **GET** /instagram/users/{username}/highlights | List Instagram highlight reels for a user (metadata only)
*InstagramApi* | [**instagramUsersUsernamePostsGet**](docs/Api/InstagramApi.md#instagramusersusernamepostsget) | **GET** /instagram/users/{username}/posts | List feed posts authored by an Instagram user
*InstagramApi* | [**instagramUsersUsernameReelsGet**](docs/Api/InstagramApi.md#instagramusersusernamereelsget) | **GET** /instagram/users/{username}/reels | List reels authored by an Instagram user
*InstagramApi* | [**instagramUsersUsernameStoriesGet**](docs/Api/InstagramApi.md#instagramusersusernamestoriesget) | **GET** /instagram/users/{username}/stories | List active Instagram stories for a user
*InstagramApi* | [**instagramUsersUsernameTaggedPostsGet**](docs/Api/InstagramApi.md#instagramusersusernametaggedpostsget) | **GET** /instagram/users/{username}/tagged-posts | List posts an Instagram user is tagged in
*LinkedinApi* | [**linkedinAdsIdGet**](docs/Api/LinkedinApi.md#linkedinadsidget) | **GET** /linkedin/ads/{id} | Get a LinkedIn Ad Library entry by ID
*LinkedinApi* | [**linkedinCompaniesSlugAffiliatedGet**](docs/Api/LinkedinApi.md#linkedincompaniesslugaffiliatedget) | **GET** /linkedin/companies/{slug}/affiliated | List a LinkedIn company&#39;s affiliated pages
*LinkedinApi* | [**linkedinCompaniesSlugGet**](docs/Api/LinkedinApi.md#linkedincompaniesslugget) | **GET** /linkedin/companies/{slug} | Get a LinkedIn company profile by URL slug
*LinkedinApi* | [**linkedinCompaniesSlugJobCountGet**](docs/Api/LinkedinApi.md#linkedincompaniesslugjobcountget) | **GET** /linkedin/companies/{slug}/job-count | Get the number of active jobs at a LinkedIn company
*LinkedinApi* | [**linkedinCompaniesSlugJobsGet**](docs/Api/LinkedinApi.md#linkedincompaniesslugjobsget) | **GET** /linkedin/companies/{slug}/jobs | List active job postings at a LinkedIn company
*LinkedinApi* | [**linkedinCompaniesSlugMemberInsightsGet**](docs/Api/LinkedinApi.md#linkedincompaniesslugmemberinsightsget) | **GET** /linkedin/companies/{slug}/member-insights | Get a LinkedIn company&#39;s aggregated member insights
*LinkedinApi* | [**linkedinCompaniesSlugPeopleGet**](docs/Api/LinkedinApi.md#linkedincompaniesslugpeopleget) | **GET** /linkedin/companies/{slug}/people | List employees of a LinkedIn company
*LinkedinApi* | [**linkedinCompaniesSlugPostsGet**](docs/Api/LinkedinApi.md#linkedincompaniesslugpostsget) | **GET** /linkedin/companies/{slug}/posts | List posts published by a LinkedIn company page
*LinkedinApi* | [**linkedinGroupsIdGet**](docs/Api/LinkedinApi.md#linkedingroupsidget) | **GET** /linkedin/groups/{id} | Get a LinkedIn group by ID
*LinkedinApi* | [**linkedinGroupsIdPostsGet**](docs/Api/LinkedinApi.md#linkedingroupsidpostsget) | **GET** /linkedin/groups/{id}/posts | List posts in a LinkedIn group
*LinkedinApi* | [**linkedinJobsIdGet**](docs/Api/LinkedinApi.md#linkedinjobsidget) | **GET** /linkedin/jobs/{id} | Get a LinkedIn job posting by ID
*LinkedinApi* | [**linkedinPostsIdCommentsCommentIdRepliesGet**](docs/Api/LinkedinApi.md#linkedinpostsidcommentscommentidrepliesget) | **GET** /linkedin/posts/{id}/comments/{comment_id}/replies | List replies to a LinkedIn comment
*LinkedinApi* | [**linkedinPostsIdCommentsGet**](docs/Api/LinkedinApi.md#linkedinpostsidcommentsget) | **GET** /linkedin/posts/{id}/comments | List top-level comments on a LinkedIn post
*LinkedinApi* | [**linkedinPostsIdGet**](docs/Api/LinkedinApi.md#linkedinpostsidget) | **GET** /linkedin/posts/{id} | Get a LinkedIn post by ID
*LinkedinApi* | [**linkedinPostsIdReactionsGet**](docs/Api/LinkedinApi.md#linkedinpostsidreactionsget) | **GET** /linkedin/posts/{id}/reactions | List users who reacted to a LinkedIn post
*LinkedinApi* | [**linkedinPostsIdRepostsGet**](docs/Api/LinkedinApi.md#linkedinpostsidrepostsget) | **GET** /linkedin/posts/{id}/reposts | List reposts of a LinkedIn post
*LinkedinApi* | [**linkedinSearchAdsGet**](docs/Api/LinkedinApi.md#linkedinsearchadsget) | **GET** /linkedin/search/ads | Search the LinkedIn Ad Library
*LinkedinApi* | [**linkedinSearchIndustriesGet**](docs/Api/LinkedinApi.md#linkedinsearchindustriesget) | **GET** /linkedin/search/industries | Resolve a free-text industry name to LinkedIn industry IDs
*LinkedinApi* | [**linkedinSearchJobsGet**](docs/Api/LinkedinApi.md#linkedinsearchjobsget) | **GET** /linkedin/search/jobs | Search LinkedIn jobs by keyword and filters
*LinkedinApi* | [**linkedinSearchLocationsGet**](docs/Api/LinkedinApi.md#linkedinsearchlocationsget) | **GET** /linkedin/search/locations | Resolve a free-text location into LinkedIn geocode tokens
*LinkedinApi* | [**linkedinSearchPeopleGet**](docs/Api/LinkedinApi.md#linkedinsearchpeopleget) | **GET** /linkedin/search/people | Search LinkedIn people by name, title, company, etc.
*LinkedinApi* | [**linkedinSearchPostsGet**](docs/Api/LinkedinApi.md#linkedinsearchpostsget) | **GET** /linkedin/search/posts | Search LinkedIn posts by keyword
*LinkedinApi* | [**linkedinSearchSchoolsGet**](docs/Api/LinkedinApi.md#linkedinsearchschoolsget) | **GET** /linkedin/search/schools | Search LinkedIn schools by keyword
*LinkedinApi* | [**linkedinUsersUsernameAboutGet**](docs/Api/LinkedinApi.md#linkedinusersusernameaboutget) | **GET** /linkedin/users/{username}/about | Get a LinkedIn profile&#39;s &#39;about&#39; metadata
*LinkedinApi* | [**linkedinUsersUsernameCertificationsGet**](docs/Api/LinkedinApi.md#linkedinusersusernamecertificationsget) | **GET** /linkedin/users/{username}/certifications | List a LinkedIn user&#39;s certifications
*LinkedinApi* | [**linkedinUsersUsernameCommentsGet**](docs/Api/LinkedinApi.md#linkedinusersusernamecommentsget) | **GET** /linkedin/users/{username}/comments | List comments authored by a LinkedIn user
*LinkedinApi* | [**linkedinUsersUsernameContactGet**](docs/Api/LinkedinApi.md#linkedinusersusernamecontactget) | **GET** /linkedin/users/{username}/contact | Get a LinkedIn user&#39;s public contact info
*LinkedinApi* | [**linkedinUsersUsernameEducationsGet**](docs/Api/LinkedinApi.md#linkedinusersusernameeducationsget) | **GET** /linkedin/users/{username}/educations | List a LinkedIn user&#39;s education
*LinkedinApi* | [**linkedinUsersUsernameExperienceGet**](docs/Api/LinkedinApi.md#linkedinusersusernameexperienceget) | **GET** /linkedin/users/{username}/experience | List a LinkedIn user&#39;s work experience
*LinkedinApi* | [**linkedinUsersUsernameFollowerCountGet**](docs/Api/LinkedinApi.md#linkedinusersusernamefollowercountget) | **GET** /linkedin/users/{username}/follower-count | Get a LinkedIn user&#39;s follower &amp; connection counts
*LinkedinApi* | [**linkedinUsersUsernameGet**](docs/Api/LinkedinApi.md#linkedinusersusernameget) | **GET** /linkedin/users/{username} | Get a LinkedIn user profile by URL slug
*LinkedinApi* | [**linkedinUsersUsernameHonorsGet**](docs/Api/LinkedinApi.md#linkedinusersusernamehonorsget) | **GET** /linkedin/users/{username}/honors | List a LinkedIn user&#39;s honors and awards
*LinkedinApi* | [**linkedinUsersUsernameImagesGet**](docs/Api/LinkedinApi.md#linkedinusersusernameimagesget) | **GET** /linkedin/users/{username}/images | List image posts authored by a LinkedIn user
*LinkedinApi* | [**linkedinUsersUsernameInterestsCompaniesGet**](docs/Api/LinkedinApi.md#linkedinusersusernameinterestscompaniesget) | **GET** /linkedin/users/{username}/interests/companies | List companies a LinkedIn user follows
*LinkedinApi* | [**linkedinUsersUsernameInterestsGroupsGet**](docs/Api/LinkedinApi.md#linkedinusersusernameinterestsgroupsget) | **GET** /linkedin/users/{username}/interests/groups | List LinkedIn groups a user follows
*LinkedinApi* | [**linkedinUsersUsernamePostsGet**](docs/Api/LinkedinApi.md#linkedinusersusernamepostsget) | **GET** /linkedin/users/{username}/posts | List posts authored by a LinkedIn user
*LinkedinApi* | [**linkedinUsersUsernamePublicationsGet**](docs/Api/LinkedinApi.md#linkedinusersusernamepublicationsget) | **GET** /linkedin/users/{username}/publications | List a LinkedIn user&#39;s publications
*LinkedinApi* | [**linkedinUsersUsernameReactionsGet**](docs/Api/LinkedinApi.md#linkedinusersusernamereactionsget) | **GET** /linkedin/users/{username}/reactions | List reactions a LinkedIn user has placed on posts
*LinkedinApi* | [**linkedinUsersUsernameRecommendationsGet**](docs/Api/LinkedinApi.md#linkedinusersusernamerecommendationsget) | **GET** /linkedin/users/{username}/recommendations | List recommendations written for a LinkedIn user
*LinkedinApi* | [**linkedinUsersUsernameSkillsGet**](docs/Api/LinkedinApi.md#linkedinusersusernameskillsget) | **GET** /linkedin/users/{username}/skills | List a LinkedIn user&#39;s skills
*LinkedinApi* | [**linkedinUsersUsernameVideosGet**](docs/Api/LinkedinApi.md#linkedinusersusernamevideosget) | **GET** /linkedin/users/{username}/videos | List video posts authored by a LinkedIn user
*LinkedinApi* | [**linkedinUsersUsernameVolunteersGet**](docs/Api/LinkedinApi.md#linkedinusersusernamevolunteersget) | **GET** /linkedin/users/{username}/volunteers | List a LinkedIn user&#39;s volunteer experience
*LocalApi* | [**localSearchPost**](docs/Api/LocalApi.md#localsearchpost) | **POST** /local/search | Search Local Finder
*MapsApi* | [**mapsSearchPost**](docs/Api/MapsApi.md#mapssearchpost) | **POST** /maps/search | Search Maps
*NewsApi* | [**newsSearchPost**](docs/Api/NewsApi.md#newssearchpost) | **POST** /news/search | Search News
*RedditApi* | [**redditFeedHomeGet**](docs/Api/RedditApi.md#redditfeedhomeget) | **GET** /reddit/feed/home | Browse Reddit&#39;s anonymous home feed
*RedditApi* | [**redditFeedNewsGet**](docs/Api/RedditApi.md#redditfeednewsget) | **GET** /reddit/feed/news | Browse Reddit&#39;s news feed
*RedditApi* | [**redditFeedPopularGet**](docs/Api/RedditApi.md#redditfeedpopularget) | **GET** /reddit/feed/popular | Browse Reddit&#39;s popular feed
*RedditApi* | [**redditPostsIdCommentsGet**](docs/Api/RedditApi.md#redditpostsidcommentsget) | **GET** /reddit/posts/{id}/comments | List Reddit comments on a post
*RedditApi* | [**redditPostsIdGet**](docs/Api/RedditApi.md#redditpostsidget) | **GET** /reddit/posts/{id} | Get a Reddit post by id
*RedditApi* | [**redditSubredditsNameGet**](docs/Api/RedditApi.md#redditsubredditsnameget) | **GET** /reddit/subreddits/{name} | Get a Reddit subreddit by name
*RedditApi* | [**redditTrendingSearchesGet**](docs/Api/RedditApi.md#reddittrendingsearchesget) | **GET** /reddit/trending-searches | List Reddit&#39;s current trending search queries
*RedditApi* | [**redditUsersUsernameCommentsGet**](docs/Api/RedditApi.md#redditusersusernamecommentsget) | **GET** /reddit/users/{username}/comments | List Reddit comments authored by a user
*RedditApi* | [**redditUsersUsernameGet**](docs/Api/RedditApi.md#redditusersusernameget) | **GET** /reddit/users/{username} | Get a Reddit user profile by username
*RedditApi* | [**redditUsersUsernamePostsGet**](docs/Api/RedditApi.md#redditusersusernamepostsget) | **GET** /reddit/users/{username}/posts | List Reddit posts authored by a user
*SeoApi* | [**seoBacklinksAnchorsPost**](docs/Api/SeoApi.md#seobacklinksanchorspost) | **POST** /seo/backlinks/anchors | Get anchor texts used in backlinks to a target
*SeoApi* | [**seoBacklinksBulkBacklinksPost**](docs/Api/SeoApi.md#seobacklinksbulkbacklinkspost) | **POST** /seo/backlinks/bulk-backlinks | Count backlinks for many targets
*SeoApi* | [**seoBacklinksBulkNewLostBacklinksPost**](docs/Api/SeoApi.md#seobacklinksbulknewlostbacklinkspost) | **POST** /seo/backlinks/bulk-new-lost-backlinks | Count new and lost backlinks for many targets
*SeoApi* | [**seoBacklinksBulkNewLostReferringDomainsPost**](docs/Api/SeoApi.md#seobacklinksbulknewlostreferringdomainspost) | **POST** /seo/backlinks/bulk-new-lost-referring-domains | Count new and lost referring domains for many targets
*SeoApi* | [**seoBacklinksBulkPagesSummaryPost**](docs/Api/SeoApi.md#seobacklinksbulkpagessummarypost) | **POST** /seo/backlinks/bulk-pages-summary | Summarize backlinks for many pages at once
*SeoApi* | [**seoBacklinksBulkRanksPost**](docs/Api/SeoApi.md#seobacklinksbulkrankspost) | **POST** /seo/backlinks/bulk-ranks | Get backlink ranks for many targets
*SeoApi* | [**seoBacklinksBulkReferringDomainsPost**](docs/Api/SeoApi.md#seobacklinksbulkreferringdomainspost) | **POST** /seo/backlinks/bulk-referring-domains | Count referring domains for many targets
*SeoApi* | [**seoBacklinksBulkSpamScorePost**](docs/Api/SeoApi.md#seobacklinksbulkspamscorepost) | **POST** /seo/backlinks/bulk-spam-score | Get spam scores for many targets
*SeoApi* | [**seoBacklinksCompetitorsPost**](docs/Api/SeoApi.md#seobacklinkscompetitorspost) | **POST** /seo/backlinks/competitors | Find competitors by shared referring domains
*SeoApi* | [**seoBacklinksDomainIntersectionPost**](docs/Api/SeoApi.md#seobacklinksdomainintersectionpost) | **POST** /seo/backlinks/domain-intersection | Find domains linking to multiple targets
*SeoApi* | [**seoBacklinksDomainPagesPost**](docs/Api/SeoApi.md#seobacklinksdomainpagespost) | **POST** /seo/backlinks/domain-pages | List target pages ranked by backlinks
*SeoApi* | [**seoBacklinksDomainPagesSummaryPost**](docs/Api/SeoApi.md#seobacklinksdomainpagessummarypost) | **POST** /seo/backlinks/domain-pages-summary | Summarize backlinks for each page of a target
*SeoApi* | [**seoBacklinksHistoryPost**](docs/Api/SeoApi.md#seobacklinkshistorypost) | **POST** /seo/backlinks/history | Get historical backlink metrics for a target
*SeoApi* | [**seoBacklinksListPost**](docs/Api/SeoApi.md#seobacklinkslistpost) | **POST** /seo/backlinks/list | List individual backlinks pointing to a target
*SeoApi* | [**seoBacklinksPageIntersectionPost**](docs/Api/SeoApi.md#seobacklinkspageintersectionpost) | **POST** /seo/backlinks/page-intersection | Find pages linking to multiple targets
*SeoApi* | [**seoBacklinksReferringDomainsPost**](docs/Api/SeoApi.md#seobacklinksreferringdomainspost) | **POST** /seo/backlinks/referring-domains | List referring domains pointing to a target
*SeoApi* | [**seoBacklinksReferringNetworksPost**](docs/Api/SeoApi.md#seobacklinksreferringnetworkspost) | **POST** /seo/backlinks/referring-networks | List referring IP networks pointing to a target
*SeoApi* | [**seoBacklinksSummaryPost**](docs/Api/SeoApi.md#seobacklinkssummarypost) | **POST** /seo/backlinks/summary | Get the backlink profile summary for a target
*SeoApi* | [**seoBacklinksTimeseriesNewLostPost**](docs/Api/SeoApi.md#seobacklinkstimeseriesnewlostpost) | **POST** /seo/backlinks/timeseries-new-lost | Get new and lost backlinks over time
*SeoApi* | [**seoBacklinksTimeseriesPost**](docs/Api/SeoApi.md#seobacklinkstimeseriespost) | **POST** /seo/backlinks/timeseries | Get backlink metrics over time
*SeoApi* | [**seoCompetitorsBulkTrafficPost**](docs/Api/SeoApi.md#seocompetitorsbulktrafficpost) | **POST** /seo/competitors/bulk-traffic | Estimate organic traffic for domains
*SeoApi* | [**seoCompetitorsDomainIntersectionPost**](docs/Api/SeoApi.md#seocompetitorsdomainintersectionpost) | **POST** /seo/competitors/domain-intersection | Find keywords two domains both rank for
*SeoApi* | [**seoCompetitorsDomainPost**](docs/Api/SeoApi.md#seocompetitorsdomainpost) | **POST** /seo/competitors/domain | Find a domain&#39;s organic competitors
*SeoApi* | [**seoCompetitorsDomainRankOverviewPost**](docs/Api/SeoApi.md#seocompetitorsdomainrankoverviewpost) | **POST** /seo/competitors/domain-rank-overview | Get a domain&#39;s ranking and traffic overview
*SeoApi* | [**seoCompetitorsHistoricalBulkTrafficPost**](docs/Api/SeoApi.md#seocompetitorshistoricalbulktrafficpost) | **POST** /seo/competitors/historical-bulk-traffic | Estimate historical traffic for domains
*SeoApi* | [**seoCompetitorsHistoricalRankOverviewPost**](docs/Api/SeoApi.md#seocompetitorshistoricalrankoverviewpost) | **POST** /seo/competitors/historical-rank-overview | Get a domain&#39;s historical ranking overview
*SeoApi* | [**seoCompetitorsHistoricalSerpsPost**](docs/Api/SeoApi.md#seocompetitorshistoricalserpspost) | **POST** /seo/competitors/historical-serps | Get historical SERP snapshots for a keyword
*SeoApi* | [**seoCompetitorsPageIntersectionPost**](docs/Api/SeoApi.md#seocompetitorspageintersectionpost) | **POST** /seo/competitors/page-intersection | Find keywords specific pages rank for
*SeoApi* | [**seoCompetitorsRankedKeywordsPost**](docs/Api/SeoApi.md#seocompetitorsrankedkeywordspost) | **POST** /seo/competitors/ranked-keywords | Find the keywords a domain ranks for
*SeoApi* | [**seoCompetitorsRelevantPagesPost**](docs/Api/SeoApi.md#seocompetitorsrelevantpagespost) | **POST** /seo/competitors/relevant-pages | List a domain&#39;s top ranking pages
*SeoApi* | [**seoCompetitorsSerpPost**](docs/Api/SeoApi.md#seocompetitorsserppost) | **POST** /seo/competitors/serp | Find domains competing for keywords
*SeoApi* | [**seoCompetitorsSubdomainsPost**](docs/Api/SeoApi.md#seocompetitorssubdomainspost) | **POST** /seo/competitors/subdomains | List a domain&#39;s subdomains with traffic
*SeoApi* | [**seoKeywordsAutocompletePost**](docs/Api/SeoApi.md#seokeywordsautocompletepost) | **POST** /seo/keywords/autocomplete | Collect autocomplete keyword suggestions
*SeoApi* | [**seoKeywordsDifficultyPost**](docs/Api/SeoApi.md#seokeywordsdifficultypost) | **POST** /seo/keywords/difficulty | Score keyword difficulty
*SeoApi* | [**seoKeywordsForSitePost**](docs/Api/SeoApi.md#seokeywordsforsitepost) | **POST** /seo/keywords/for-site | Find keywords a domain ranks for
*SeoApi* | [**seoKeywordsHistoryPost**](docs/Api/SeoApi.md#seokeywordshistorypost) | **POST** /seo/keywords/history | Get historical keyword data
*SeoApi* | [**seoKeywordsIdeasPost**](docs/Api/SeoApi.md#seokeywordsideaspost) | **POST** /seo/keywords/ideas | Discover keyword ideas
*SeoApi* | [**seoKeywordsIntentPost**](docs/Api/SeoApi.md#seokeywordsintentpost) | **POST** /seo/keywords/intent | Classify keyword search intent
*SeoApi* | [**seoKeywordsOverviewPost**](docs/Api/SeoApi.md#seokeywordsoverviewpost) | **POST** /seo/keywords/overview | Look up keyword metrics
*SeoApi* | [**seoKeywordsRelatedPost**](docs/Api/SeoApi.md#seokeywordsrelatedpost) | **POST** /seo/keywords/related | Find related keywords
*SeoApi* | [**seoKeywordsSuggestionsPost**](docs/Api/SeoApi.md#seokeywordssuggestionspost) | **POST** /seo/keywords/suggestions | Find keyword suggestions
*SeoApi* | [**seoSerpPost**](docs/Api/SeoApi.md#seoserppost) | **POST** /seo/serp | Collect organic SERP SEO evidence
*ThreadsApi* | [**threadsSearchProfilesGet**](docs/Api/ThreadsApi.md#threadssearchprofilesget) | **GET** /threads/search/profiles | Search Threads users by keyword
*ThreadsApi* | [**threadsSearchRecentGet**](docs/Api/ThreadsApi.md#threadssearchrecentget) | **GET** /threads/search/recent | Search recent Threads posts
*ThreadsApi* | [**threadsSearchTopGet**](docs/Api/ThreadsApi.md#threadssearchtopget) | **GET** /threads/search/top | Search top Threads posts
*ThreadsApi* | [**threadsUsersUsernameGet**](docs/Api/ThreadsApi.md#threadsusersusernameget) | **GET** /threads/users/{username} | Get a Threads user profile by username
*ThreadsApi* | [**threadsUsersUsernamePostsGet**](docs/Api/ThreadsApi.md#threadsusersusernamepostsget) | **GET** /threads/users/{username}/posts | List Threads posts authored by a user
*ThreadsApi* | [**threadsUsersUsernameRepliesGet**](docs/Api/ThreadsApi.md#threadsusersusernamerepliesget) | **GET** /threads/users/{username}/replies | List Threads replies authored by a user
*ThreadsApi* | [**threadsUsersUsernameRepostsGet**](docs/Api/ThreadsApi.md#threadsusersusernamerepostsget) | **GET** /threads/users/{username}/reposts | List Threads reposts by a user
*TiktokApi* | [**tiktokFeedRecommendedPost**](docs/Api/TiktokApi.md#tiktokfeedrecommendedpost) | **POST** /tiktok/feed/recommended | Get TikTok recommendation videos
*TiktokApi* | [**tiktokHashtagsIdGet**](docs/Api/TiktokApi.md#tiktokhashtagsidget) | **GET** /tiktok/hashtags/{id} | Get a TikTok hashtag by ID
*TiktokApi* | [**tiktokHashtagsIdVideosGet**](docs/Api/TiktokApi.md#tiktokhashtagsidvideosget) | **GET** /tiktok/hashtags/{id}/videos | List videos tagged with a TikTok hashtag
*TiktokApi* | [**tiktokMusicIdGet**](docs/Api/TiktokApi.md#tiktokmusicidget) | **GET** /tiktok/music/{id} | Get a TikTok music track by ID
*TiktokApi* | [**tiktokMusicIdVideosGet**](docs/Api/TiktokApi.md#tiktokmusicidvideosget) | **GET** /tiktok/music/{id}/videos | List videos using a TikTok music track
*TiktokApi* | [**tiktokSearchGet**](docs/Api/TiktokApi.md#tiktoksearchget) | **GET** /tiktok/search | General TikTok search (returns videos)
*TiktokApi* | [**tiktokSearchHashtagsGet**](docs/Api/TiktokApi.md#tiktoksearchhashtagsget) | **GET** /tiktok/search/hashtags | Search TikTok hashtags by keyword
*TiktokApi* | [**tiktokSearchUsersGet**](docs/Api/TiktokApi.md#tiktoksearchusersget) | **GET** /tiktok/search/users | Search TikTok users by keyword
*TiktokApi* | [**tiktokSearchVideosGet**](docs/Api/TiktokApi.md#tiktoksearchvideosget) | **GET** /tiktok/search/videos | Search TikTok videos by keyword
*TiktokApi* | [**tiktokUsersIdFollowersGet**](docs/Api/TiktokApi.md#tiktokusersidfollowersget) | **GET** /tiktok/users/{id}/followers | List a TikTok user&#39;s followers
*TiktokApi* | [**tiktokUsersIdFollowingGet**](docs/Api/TiktokApi.md#tiktokusersidfollowingget) | **GET** /tiktok/users/{id}/following | List users a TikTok user is following
*TiktokApi* | [**tiktokUsersIdGet**](docs/Api/TiktokApi.md#tiktokusersidget) | **GET** /tiktok/users/{id} | Get a TikTok user profile
*TiktokApi* | [**tiktokUsersIdLikesGet**](docs/Api/TiktokApi.md#tiktokusersidlikesget) | **GET** /tiktok/users/{id}/likes | List videos liked by a TikTok user
*TiktokApi* | [**tiktokUsersIdVideosGet**](docs/Api/TiktokApi.md#tiktokusersidvideosget) | **GET** /tiktok/users/{id}/videos | List videos posted by a TikTok user
*TiktokApi* | [**tiktokUsersResolveGet**](docs/Api/TiktokApi.md#tiktokusersresolveget) | **GET** /tiktok/users/resolve | Resolve a TikTok username to a user id
*TiktokApi* | [**tiktokVideosBatchPost**](docs/Api/TiktokApi.md#tiktokvideosbatchpost) | **POST** /tiktok/videos/batch | Batch-fetch TikTok videos by ID
*TiktokApi* | [**tiktokVideosIdCommentsCommentIdRepliesGet**](docs/Api/TiktokApi.md#tiktokvideosidcommentscommentidrepliesget) | **GET** /tiktok/videos/{id}/comments/{comment_id}/replies | List replies to a TikTok comment
*TiktokApi* | [**tiktokVideosIdCommentsGet**](docs/Api/TiktokApi.md#tiktokvideosidcommentsget) | **GET** /tiktok/videos/{id}/comments | List top-level comments on a TikTok video
*TiktokApi* | [**tiktokVideosIdGet**](docs/Api/TiktokApi.md#tiktokvideosidget) | **GET** /tiktok/videos/{id} | Get a TikTok video by ID
*TiktokApi* | [**tiktokVideosResolveGet**](docs/Api/TiktokApi.md#tiktokvideosresolveget) | **GET** /tiktok/videos/resolve | Resolve a TikTok share URL to a video
*XApi* | [**xAutocompleteGet**](docs/Api/XApi.md#xautocompleteget) | **GET** /x/autocomplete | Autocomplete X users, topics, hashtags, and cashtags
*XApi* | [**xCommunitiesIdAboutGet**](docs/Api/XApi.md#xcommunitiesidaboutget) | **GET** /x/communities/{id}/about | Get an X Community about timeline
*XApi* | [**xCommunitiesIdGet**](docs/Api/XApi.md#xcommunitiesidget) | **GET** /x/communities/{id} | Get X Community by ID
*XApi* | [**xCommunitiesIdMediaGet**](docs/Api/XApi.md#xcommunitiesidmediaget) | **GET** /x/communities/{id}/media | Get media Posts from an X Community
*XApi* | [**xCommunitiesIdMemberSearchGet**](docs/Api/XApi.md#xcommunitiesidmembersearchget) | **GET** /x/communities/{id}/member_search | Search members in an X Community
*XApi* | [**xCommunitiesIdMembersGet**](docs/Api/XApi.md#xcommunitiesidmembersget) | **GET** /x/communities/{id}/members | Get members of an X Community
*XApi* | [**xCommunitiesIdModeratorsGet**](docs/Api/XApi.md#xcommunitiesidmoderatorsget) | **GET** /x/communities/{id}/moderators | Get moderators of an X Community
*XApi* | [**xCommunitiesIdTweetsGet**](docs/Api/XApi.md#xcommunitiesidtweetsget) | **GET** /x/communities/{id}/tweets | Get Posts from an X Community
*XApi* | [**xCommunitiesSearchGet**](docs/Api/XApi.md#xcommunitiessearchget) | **GET** /x/communities/search | Search X Communities
*XApi* | [**xFriendshipsShowGet**](docs/Api/XApi.md#xfriendshipsshowget) | **GET** /x/friendships/show | Check whether one X user follows another
*XApi* | [**xListsIdFollowersGet**](docs/Api/XApi.md#xlistsidfollowersget) | **GET** /x/lists/{id}/followers | Get followers/subscribers of an X List
*XApi* | [**xListsIdMembersGet**](docs/Api/XApi.md#xlistsidmembersget) | **GET** /x/lists/{id}/members | Get members of an X List
*XApi* | [**xListsIdTweetsGet**](docs/Api/XApi.md#xlistsidtweetsget) | **GET** /x/lists/{id}/tweets | Get Posts from an X List
*XApi* | [**xListsSearchGet**](docs/Api/XApi.md#xlistssearchget) | **GET** /x/lists/search | Search X Lists
*XApi* | [**xTrendsByWoeidWoeidGet**](docs/Api/XApi.md#xtrendsbywoeidwoeidget) | **GET** /x/trends/by/woeid/{woeid} | Get X trends by WOEID
*XApi* | [**xTweetsGet**](docs/Api/XApi.md#xtweetsget) | **GET** /x/tweets | Get X Posts by IDs
*XApi* | [**xTweetsIdArticleGet**](docs/Api/XApi.md#xtweetsidarticleget) | **GET** /x/tweets/{id}/article | Get the article-style payload for an X Post
*XApi* | [**xTweetsIdGet**](docs/Api/XApi.md#xtweetsidget) | **GET** /x/tweets/{id} | Get X Post by ID
*XApi* | [**xTweetsIdLikingUsersGet**](docs/Api/XApi.md#xtweetsidlikingusersget) | **GET** /x/tweets/{id}/liking_users | Get users who liked an X Post
*XApi* | [**xTweetsIdQuoteTweetsGet**](docs/Api/XApi.md#xtweetsidquotetweetsget) | **GET** /x/tweets/{id}/quote_tweets | Get quote Posts for an X Post
*XApi* | [**xTweetsIdRetweetedByGet**](docs/Api/XApi.md#xtweetsidretweetedbyget) | **GET** /x/tweets/{id}/retweeted_by | Get users who reposted an X Post
*XApi* | [**xTweetsIdTranslationGet**](docs/Api/XApi.md#xtweetsidtranslationget) | **GET** /x/tweets/{id}/translation | Translate an X Post
*XApi* | [**xTweetsSearchRecentGet**](docs/Api/XApi.md#xtweetssearchrecentget) | **GET** /x/tweets/search/recent | Search recent X Posts
*XApi* | [**xUsersByGet**](docs/Api/XApi.md#xusersbyget) | **GET** /x/users/by | Get X users by usernames
*XApi* | [**xUsersByUsernameUsernameGet**](docs/Api/XApi.md#xusersbyusernameusernameget) | **GET** /x/users/by/username/{username} | Get X user by username
*XApi* | [**xUsersGet**](docs/Api/XApi.md#xusersget) | **GET** /x/users | Get X users by IDs
*XApi* | [**xUsersIdFollowersGet**](docs/Api/XApi.md#xusersidfollowersget) | **GET** /x/users/{id}/followers | Get an X user&#39;s followers
*XApi* | [**xUsersIdFollowersIdsGet**](docs/Api/XApi.md#xusersidfollowersidsget) | **GET** /x/users/{id}/followers/ids | Get follower IDs for an X user
*XApi* | [**xUsersIdFollowingGet**](docs/Api/XApi.md#xusersidfollowingget) | **GET** /x/users/{id}/following | Get users followed by an X user
*XApi* | [**xUsersIdFollowingIdsGet**](docs/Api/XApi.md#xusersidfollowingidsget) | **GET** /x/users/{id}/following/ids | Get following IDs for an X user
*XApi* | [**xUsersIdGet**](docs/Api/XApi.md#xusersidget) | **GET** /x/users/{id} | Get X user by ID
*XApi* | [**xUsersIdLikedTweetsGet**](docs/Api/XApi.md#xusersidlikedtweetsget) | **GET** /x/users/{id}/liked_tweets | Get Posts liked by an X user
*XApi* | [**xUsersIdProfileTranslationGet**](docs/Api/XApi.md#xusersidprofiletranslationget) | **GET** /x/users/{id}/profile_translation | Translate an X user profile
*XApi* | [**xUsersIdTweetsGet**](docs/Api/XApi.md#xusersidtweetsget) | **GET** /x/users/{id}/tweets | Get Posts authored by an X user
*XApi* | [**xUsersIdVerifiedFollowersGet**](docs/Api/XApi.md#xusersidverifiedfollowersget) | **GET** /x/users/{id}/verified_followers | Get verified followers for an X user
*YoutubeApi* | [**youtubeChannelsChannelIdGet**](docs/Api/YoutubeApi.md#youtubechannelschannelidget) | **GET** /youtube/channels/{channel_id} | Get a YouTube channel by id
*YoutubeApi* | [**youtubeChannelsChannelIdShortsGet**](docs/Api/YoutubeApi.md#youtubechannelschannelidshortsget) | **GET** /youtube/channels/{channel_id}/shorts | List Shorts uploaded by a YouTube channel
*YoutubeApi* | [**youtubeChannelsChannelIdVideosGet**](docs/Api/YoutubeApi.md#youtubechannelschannelidvideosget) | **GET** /youtube/channels/{channel_id}/videos | List videos uploaded by a YouTube channel
*YoutubeApi* | [**youtubeResolveChannelIdGet**](docs/Api/YoutubeApi.md#youtuberesolvechannelidget) | **GET** /youtube/resolve/channel-id | Resolve a YouTube channel URL to its UC… channel id
*YoutubeApi* | [**youtubeSearchGet**](docs/Api/YoutubeApi.md#youtubesearchget) | **GET** /youtube/search | Search YouTube videos by keyword
*YoutubeApi* | [**youtubeTrendingGet**](docs/Api/YoutubeApi.md#youtubetrendingget) | **GET** /youtube/trending | Browse YouTube&#39;s trending videos
*YoutubeApi* | [**youtubeVideosVideoIdGet**](docs/Api/YoutubeApi.md#youtubevideosvideoidget) | **GET** /youtube/videos/{video_id} | Get a YouTube video by id
*YoutubeApi* | [**youtubeVideosVideoIdRelatedGet**](docs/Api/YoutubeApi.md#youtubevideosvideoidrelatedget) | **GET** /youtube/videos/{video_id}/related | List YouTube videos related to a given video

## Models

- [Author](docs/Model/Author.md)
- [Billing](docs/Model/Billing.md)
- [BrowserHtmlPost200Response](docs/Model/BrowserHtmlPost200Response.md)
- [BrowserHtmlRequest](docs/Model/BrowserHtmlRequest.md)
- [BrowserHtmlResult](docs/Model/BrowserHtmlResult.md)
- [BrowserLinksPost200Response](docs/Model/BrowserLinksPost200Response.md)
- [BrowserLinksRequest](docs/Model/BrowserLinksRequest.md)
- [BrowserLinksResult](docs/Model/BrowserLinksResult.md)
- [BrowserMarkdownPost200Response](docs/Model/BrowserMarkdownPost200Response.md)
- [BrowserMarkdownRequest](docs/Model/BrowserMarkdownRequest.md)
- [BrowserMarkdownResult](docs/Model/BrowserMarkdownResult.md)
- [BrowserScreenshotPost200Response](docs/Model/BrowserScreenshotPost200Response.md)
- [BrowserScreenshotRequest](docs/Model/BrowserScreenshotRequest.md)
- [BrowserScreenshotRequestViewport](docs/Model/BrowserScreenshotRequestViewport.md)
- [BrowserScreenshotResult](docs/Model/BrowserScreenshotResult.md)
- [Comment](docs/Model/Comment.md)
- [DataForSeoFilter](docs/Model/DataForSeoFilter.md)
- [DataForSeoFilterAnyOf](docs/Model/DataForSeoFilterAnyOf.md)
- [DataForSeoFilterCondition](docs/Model/DataForSeoFilterCondition.md)
- [DataForSeoFilterValue](docs/Model/DataForSeoFilterValue.md)
- [DataForSeoFilterValueAnyOfInner](docs/Model/DataForSeoFilterValueAnyOfInner.md)
- [DataForSeoOrderByRule](docs/Model/DataForSeoOrderByRule.md)
- [Error](docs/Model/Error.md)
- [ErrorBilling](docs/Model/ErrorBilling.md)
- [ErrorResponse](docs/Model/ErrorResponse.md)
- [EventsSearchPost200Response](docs/Model/EventsSearchPost200Response.md)
- [EventsSearchRequest](docs/Model/EventsSearchRequest.md)
- [EventsSearchResponse](docs/Model/EventsSearchResponse.md)
- [GeoEngine](docs/Model/GeoEngine.md)
- [GeoGroupMetric](docs/Model/GeoGroupMetric.md)
- [GeoKeywordSearchVolumeRecord](docs/Model/GeoKeywordSearchVolumeRecord.md)
- [GeoKeywordSearchVolumeRequest](docs/Model/GeoKeywordSearchVolumeRequest.md)
- [GeoKeywordSearchVolumeRequestLocation](docs/Model/GeoKeywordSearchVolumeRequestLocation.md)
- [GeoKeywordSearchVolumeResponse](docs/Model/GeoKeywordSearchVolumeResponse.md)
- [GeoKeywordsSearchVolumePost200Response](docs/Model/GeoKeywordsSearchVolumePost200Response.md)
- [GeoMentionBrandEntity](docs/Model/GeoMentionBrandEntity.md)
- [GeoMentionBreakdown](docs/Model/GeoMentionBreakdown.md)
- [GeoMentionItem](docs/Model/GeoMentionItem.md)
- [GeoMentionMonthly](docs/Model/GeoMentionMonthly.md)
- [GeoMentionRecord](docs/Model/GeoMentionRecord.md)
- [GeoMentionSearchResult](docs/Model/GeoMentionSearchResult.md)
- [GeoMentionSource](docs/Model/GeoMentionSource.md)
- [GeoMentionsAggregatedMetricsPost200Response](docs/Model/GeoMentionsAggregatedMetricsPost200Response.md)
- [GeoMentionsAggregatedMetricsRequest](docs/Model/GeoMentionsAggregatedMetricsRequest.md)
- [GeoMentionsAggregatedMetricsRequestFilters](docs/Model/GeoMentionsAggregatedMetricsRequestFilters.md)
- [GeoMentionsAggregatedMetricsRequestFiltersAnyOf](docs/Model/GeoMentionsAggregatedMetricsRequestFiltersAnyOf.md)
- [GeoMentionsAggregatedMetricsRequestFiltersAnyOf1](docs/Model/GeoMentionsAggregatedMetricsRequestFiltersAnyOf1.md)
- [GeoMentionsAggregatedMetricsResponse](docs/Model/GeoMentionsAggregatedMetricsResponse.md)
- [GeoMentionsCrossAggregatedMetricsPost200Response](docs/Model/GeoMentionsCrossAggregatedMetricsPost200Response.md)
- [GeoMentionsCrossAggregatedMetricsRequest](docs/Model/GeoMentionsCrossAggregatedMetricsRequest.md)
- [GeoMentionsCrossAggregatedMetricsResponse](docs/Model/GeoMentionsCrossAggregatedMetricsResponse.md)
- [GeoMentionsCrossGroup](docs/Model/GeoMentionsCrossGroup.md)
- [GeoMentionsSearchPost200Response](docs/Model/GeoMentionsSearchPost200Response.md)
- [GeoMentionsSearchRequest](docs/Model/GeoMentionsSearchRequest.md)
- [GeoMentionsSearchRequestFilters](docs/Model/GeoMentionsSearchRequestFilters.md)
- [GeoMentionsSearchResponse](docs/Model/GeoMentionsSearchResponse.md)
- [GeoMentionsTarget](docs/Model/GeoMentionsTarget.md)
- [GeoMentionsTopDomainsPost200Response](docs/Model/GeoMentionsTopDomainsPost200Response.md)
- [GeoMentionsTopDomainsRequest](docs/Model/GeoMentionsTopDomainsRequest.md)
- [GeoMentionsTopDomainsResponse](docs/Model/GeoMentionsTopDomainsResponse.md)
- [GeoMentionsTopPagesPost200Response](docs/Model/GeoMentionsTopPagesPost200Response.md)
- [GeoMentionsTopPagesRequest](docs/Model/GeoMentionsTopPagesRequest.md)
- [GeoMentionsTopPagesResponse](docs/Model/GeoMentionsTopPagesResponse.md)
- [GeoMonthlySearch](docs/Model/GeoMonthlySearch.md)
- [GeoSerpCitation](docs/Model/GeoSerpCitation.md)
- [GeoSerpCompetitor](docs/Model/GeoSerpCompetitor.md)
- [GeoSerpImage](docs/Model/GeoSerpImage.md)
- [GeoSerpLink](docs/Model/GeoSerpLink.md)
- [GeoSerpLocation](docs/Model/GeoSerpLocation.md)
- [GeoSerpPost200Response](docs/Model/GeoSerpPost200Response.md)
- [GeoSerpReference](docs/Model/GeoSerpReference.md)
- [GeoSerpRequest](docs/Model/GeoSerpRequest.md)
- [GeoSerpResponse](docs/Model/GeoSerpResponse.md)
- [GeoSerpResult](docs/Model/GeoSerpResult.md)
- [GeoSerpResultRef](docs/Model/GeoSerpResultRef.md)
- [GeoSerpSection](docs/Model/GeoSerpSection.md)
- [GeoSerpTarget](docs/Model/GeoSerpTarget.md)
- [GeoSerpView](docs/Model/GeoSerpView.md)
- [GeoView](docs/Model/GeoView.md)
- [HackerNewsItem](docs/Model/HackerNewsItem.md)
- [HackerNewsItemType](docs/Model/HackerNewsItemType.md)
- [HackerNewsItemsIdGet200Response](docs/Model/HackerNewsItemsIdGet200Response.md)
- [HackerNewsMaxItemGet200Response](docs/Model/HackerNewsMaxItemGet200Response.md)
- [HackerNewsStoriesFeedGet200Response](docs/Model/HackerNewsStoriesFeedGet200Response.md)
- [HackerNewsStoriesFeedItemsGet200Response](docs/Model/HackerNewsStoriesFeedItemsGet200Response.md)
- [HackerNewsStoryFeed](docs/Model/HackerNewsStoryFeed.md)
- [HackerNewsUpdates](docs/Model/HackerNewsUpdates.md)
- [HackerNewsUpdatesGet200Response](docs/Model/HackerNewsUpdatesGet200Response.md)
- [HackerNewsUser](docs/Model/HackerNewsUser.md)
- [HackerNewsUsersIdGet200Response](docs/Model/HackerNewsUsersIdGet200Response.md)
- [Hashtag](docs/Model/Hashtag.md)
- [HotelAbout](docs/Model/HotelAbout.md)
- [HotelInfoLocation](docs/Model/HotelInfoLocation.md)
- [HotelInfoRequest](docs/Model/HotelInfoRequest.md)
- [HotelInfoResponse](docs/Model/HotelInfoResponse.md)
- [HotelPlace](docs/Model/HotelPlace.md)
- [HotelPrice](docs/Model/HotelPrice.md)
- [HotelPriceByDate](docs/Model/HotelPriceByDate.md)
- [HotelReviews](docs/Model/HotelReviews.md)
- [HotelSearchGeo](docs/Model/HotelSearchGeo.md)
- [HotelSearchLocation](docs/Model/HotelSearchLocation.md)
- [HotelSearchRequest](docs/Model/HotelSearchRequest.md)
- [HotelSearchResponse](docs/Model/HotelSearchResponse.md)
- [HotelSearchResult](docs/Model/HotelSearchResult.md)
- [HotelSearchResultPrices](docs/Model/HotelSearchResultPrices.md)
- [HotelSearchResultReviews](docs/Model/HotelSearchResultReviews.md)
- [HotelsInfoPost200Response](docs/Model/HotelsInfoPost200Response.md)
- [HotelsSearchPost200Response](docs/Model/HotelsSearchPost200Response.md)
- [InstagramCarouselItem](docs/Model/InstagramCarouselItem.md)
- [InstagramComment](docs/Model/InstagramComment.md)
- [InstagramExploreGet200Response](docs/Model/InstagramExploreGet200Response.md)
- [InstagramFormerUsername](docs/Model/InstagramFormerUsername.md)
- [InstagramHighlight](docs/Model/InstagramHighlight.md)
- [InstagramLocation](docs/Model/InstagramLocation.md)
- [InstagramLocationLite](docs/Model/InstagramLocationLite.md)
- [InstagramLocationsIdGet200Response](docs/Model/InstagramLocationsIdGet200Response.md)
- [InstagramLocationsIdNearbyGet200Response](docs/Model/InstagramLocationsIdNearbyGet200Response.md)
- [InstagramLocationsIdNearbyGet200ResponseData](docs/Model/InstagramLocationsIdNearbyGet200ResponseData.md)
- [InstagramPost](docs/Model/InstagramPost.md)
- [InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response](docs/Model/InstagramPostsShortcodeCommentsCommentIdRepliesGet200Response.md)
- [InstagramPostsShortcodeGet200Response](docs/Model/InstagramPostsShortcodeGet200Response.md)
- [InstagramResolveMediaIdGet200Response](docs/Model/InstagramResolveMediaIdGet200Response.md)
- [InstagramResolveMediaIdGet200ResponseData](docs/Model/InstagramResolveMediaIdGet200ResponseData.md)
- [InstagramResolveShortcodeGet200Response](docs/Model/InstagramResolveShortcodeGet200Response.md)
- [InstagramResolveShortcodeGet200ResponseData](docs/Model/InstagramResolveShortcodeGet200ResponseData.md)
- [InstagramResolveUserIdGet200Response](docs/Model/InstagramResolveUserIdGet200Response.md)
- [InstagramResolveUserIdGet200ResponseData](docs/Model/InstagramResolveUserIdGet200ResponseData.md)
- [InstagramUser](docs/Model/InstagramUser.md)
- [InstagramUserPreview](docs/Model/InstagramUserPreview.md)
- [InstagramUsersUsernameFollowersGet200Response](docs/Model/InstagramUsersUsernameFollowersGet200Response.md)
- [InstagramUsersUsernameFormerUsernamesGet200Response](docs/Model/InstagramUsersUsernameFormerUsernamesGet200Response.md)
- [InstagramUsersUsernameGet200Response](docs/Model/InstagramUsersUsernameGet200Response.md)
- [InstagramUsersUsernameHighlightsGet200Response](docs/Model/InstagramUsersUsernameHighlightsGet200Response.md)
- [LinkedinAbout](docs/Model/LinkedinAbout.md)
- [LinkedinAd](docs/Model/LinkedinAd.md)
- [LinkedinAdAdvertiser](docs/Model/LinkedinAdAdvertiser.md)
- [LinkedinAdListing](docs/Model/LinkedinAdListing.md)
- [LinkedinAdsIdGet200Response](docs/Model/LinkedinAdsIdGet200Response.md)
- [LinkedinAffiliatedPage](docs/Model/LinkedinAffiliatedPage.md)
- [LinkedinCertification](docs/Model/LinkedinCertification.md)
- [LinkedinComment](docs/Model/LinkedinComment.md)
- [LinkedinCommentCommenter](docs/Model/LinkedinCommentCommenter.md)
- [LinkedinCompaniesSlugAffiliatedGet200Response](docs/Model/LinkedinCompaniesSlugAffiliatedGet200Response.md)
- [LinkedinCompaniesSlugGet200Response](docs/Model/LinkedinCompaniesSlugGet200Response.md)
- [LinkedinCompaniesSlugJobCountGet200Response](docs/Model/LinkedinCompaniesSlugJobCountGet200Response.md)
- [LinkedinCompaniesSlugJobsGet200Response](docs/Model/LinkedinCompaniesSlugJobsGet200Response.md)
- [LinkedinCompaniesSlugMemberInsightsGet200Response](docs/Model/LinkedinCompaniesSlugMemberInsightsGet200Response.md)
- [LinkedinCompaniesSlugPeopleGet200Response](docs/Model/LinkedinCompaniesSlugPeopleGet200Response.md)
- [LinkedinCompaniesSlugPostsGet200Response](docs/Model/LinkedinCompaniesSlugPostsGet200Response.md)
- [LinkedinCompany](docs/Model/LinkedinCompany.md)
- [LinkedinCompanyHashtagsInner](docs/Model/LinkedinCompanyHashtagsInner.md)
- [LinkedinCompanyRef](docs/Model/LinkedinCompanyRef.md)
- [LinkedinContactInfo](docs/Model/LinkedinContactInfo.md)
- [LinkedinDateRange](docs/Model/LinkedinDateRange.md)
- [LinkedinEducation](docs/Model/LinkedinEducation.md)
- [LinkedinEmployeeCountRange](docs/Model/LinkedinEmployeeCountRange.md)
- [LinkedinExperience](docs/Model/LinkedinExperience.md)
- [LinkedinFollowerStats](docs/Model/LinkedinFollowerStats.md)
- [LinkedinGroup](docs/Model/LinkedinGroup.md)
- [LinkedinGroupsIdGet200Response](docs/Model/LinkedinGroupsIdGet200Response.md)
- [LinkedinHeadquarters](docs/Model/LinkedinHeadquarters.md)
- [LinkedinHonor](docs/Model/LinkedinHonor.md)
- [LinkedinInterestCompany](docs/Model/LinkedinInterestCompany.md)
- [LinkedinInterestGroup](docs/Model/LinkedinInterestGroup.md)
- [LinkedinJob](docs/Model/LinkedinJob.md)
- [LinkedinJobCompany](docs/Model/LinkedinJobCompany.md)
- [LinkedinJobCount](docs/Model/LinkedinJobCount.md)
- [LinkedinJobListing](docs/Model/LinkedinJobListing.md)
- [LinkedinJobListingCompany](docs/Model/LinkedinJobListingCompany.md)
- [LinkedinJobSalary](docs/Model/LinkedinJobSalary.md)
- [LinkedinJobsIdGet200Response](docs/Model/LinkedinJobsIdGet200Response.md)
- [LinkedinLocation](docs/Model/LinkedinLocation.md)
- [LinkedinMemberInsight](docs/Model/LinkedinMemberInsight.md)
- [LinkedinMemberInsightInsightsInner](docs/Model/LinkedinMemberInsightInsightsInner.md)
- [LinkedinPost](docs/Model/LinkedinPost.md)
- [LinkedinPostAuthor](docs/Model/LinkedinPostAuthor.md)
- [LinkedinPostReactionsInner](docs/Model/LinkedinPostReactionsInner.md)
- [LinkedinPostsIdCommentsCommentIdRepliesGet200Response](docs/Model/LinkedinPostsIdCommentsCommentIdRepliesGet200Response.md)
- [LinkedinPostsIdGet200Response](docs/Model/LinkedinPostsIdGet200Response.md)
- [LinkedinPublication](docs/Model/LinkedinPublication.md)
- [LinkedinRecommendation](docs/Model/LinkedinRecommendation.md)
- [LinkedinRecommendationRecommender](docs/Model/LinkedinRecommendationRecommender.md)
- [LinkedinSchool](docs/Model/LinkedinSchool.md)
- [LinkedinSearchAdsGet200Response](docs/Model/LinkedinSearchAdsGet200Response.md)
- [LinkedinSearchIndustriesGet200Response](docs/Model/LinkedinSearchIndustriesGet200Response.md)
- [LinkedinSearchIndustry](docs/Model/LinkedinSearchIndustry.md)
- [LinkedinSearchLocation](docs/Model/LinkedinSearchLocation.md)
- [LinkedinSearchLocationsGet200Response](docs/Model/LinkedinSearchLocationsGet200Response.md)
- [LinkedinSearchPost](docs/Model/LinkedinSearchPost.md)
- [LinkedinSearchPostAuthor](docs/Model/LinkedinSearchPostAuthor.md)
- [LinkedinSearchPostsGet200Response](docs/Model/LinkedinSearchPostsGet200Response.md)
- [LinkedinSearchSchoolsGet200Response](docs/Model/LinkedinSearchSchoolsGet200Response.md)
- [LinkedinSkill](docs/Model/LinkedinSkill.md)
- [LinkedinUser](docs/Model/LinkedinUser.md)
- [LinkedinUserComment](docs/Model/LinkedinUserComment.md)
- [LinkedinUserCommentPost](docs/Model/LinkedinUserCommentPost.md)
- [LinkedinUserImage](docs/Model/LinkedinUserImage.md)
- [LinkedinUserPreview](docs/Model/LinkedinUserPreview.md)
- [LinkedinUserReaction](docs/Model/LinkedinUserReaction.md)
- [LinkedinUserVideo](docs/Model/LinkedinUserVideo.md)
- [LinkedinUsersUsernameAboutGet200Response](docs/Model/LinkedinUsersUsernameAboutGet200Response.md)
- [LinkedinUsersUsernameCertificationsGet200Response](docs/Model/LinkedinUsersUsernameCertificationsGet200Response.md)
- [LinkedinUsersUsernameCommentsGet200Response](docs/Model/LinkedinUsersUsernameCommentsGet200Response.md)
- [LinkedinUsersUsernameContactGet200Response](docs/Model/LinkedinUsersUsernameContactGet200Response.md)
- [LinkedinUsersUsernameEducationsGet200Response](docs/Model/LinkedinUsersUsernameEducationsGet200Response.md)
- [LinkedinUsersUsernameExperienceGet200Response](docs/Model/LinkedinUsersUsernameExperienceGet200Response.md)
- [LinkedinUsersUsernameFollowerCountGet200Response](docs/Model/LinkedinUsersUsernameFollowerCountGet200Response.md)
- [LinkedinUsersUsernameGet200Response](docs/Model/LinkedinUsersUsernameGet200Response.md)
- [LinkedinUsersUsernameHonorsGet200Response](docs/Model/LinkedinUsersUsernameHonorsGet200Response.md)
- [LinkedinUsersUsernameImagesGet200Response](docs/Model/LinkedinUsersUsernameImagesGet200Response.md)
- [LinkedinUsersUsernameInterestsCompaniesGet200Response](docs/Model/LinkedinUsersUsernameInterestsCompaniesGet200Response.md)
- [LinkedinUsersUsernameInterestsGroupsGet200Response](docs/Model/LinkedinUsersUsernameInterestsGroupsGet200Response.md)
- [LinkedinUsersUsernamePublicationsGet200Response](docs/Model/LinkedinUsersUsernamePublicationsGet200Response.md)
- [LinkedinUsersUsernameReactionsGet200Response](docs/Model/LinkedinUsersUsernameReactionsGet200Response.md)
- [LinkedinUsersUsernameRecommendationsGet200Response](docs/Model/LinkedinUsersUsernameRecommendationsGet200Response.md)
- [LinkedinUsersUsernameSkillsGet200Response](docs/Model/LinkedinUsersUsernameSkillsGet200Response.md)
- [LinkedinUsersUsernameVideosGet200Response](docs/Model/LinkedinUsersUsernameVideosGet200Response.md)
- [LinkedinUsersUsernameVolunteersGet200Response](docs/Model/LinkedinUsersUsernameVolunteersGet200Response.md)
- [LinkedinVolunteer](docs/Model/LinkedinVolunteer.md)
- [LocalFinderRequest](docs/Model/LocalFinderRequest.md)
- [LocalFinderResponse](docs/Model/LocalFinderResponse.md)
- [LocalSearchPost200Response](docs/Model/LocalSearchPost200Response.md)
- [MapsSearchPost200Response](docs/Model/MapsSearchPost200Response.md)
- [MapsSearchRequest](docs/Model/MapsSearchRequest.md)
- [MapsSearchResponse](docs/Model/MapsSearchResponse.md)
- [Music](docs/Model/Music.md)
- [MusicDetail](docs/Model/MusicDetail.md)
- [NewsSearchPost200Response](docs/Model/NewsSearchPost200Response.md)
- [NewsSearchRequest](docs/Model/NewsSearchRequest.md)
- [NewsSearchResponse](docs/Model/NewsSearchResponse.md)
- [Pagination](docs/Model/Pagination.md)
- [RedditComment](docs/Model/RedditComment.md)
- [RedditFeedHomeGet200Response](docs/Model/RedditFeedHomeGet200Response.md)
- [RedditPost](docs/Model/RedditPost.md)
- [RedditPostSubreddit](docs/Model/RedditPostSubreddit.md)
- [RedditPostsIdCommentsGet200Response](docs/Model/RedditPostsIdCommentsGet200Response.md)
- [RedditPostsIdGet200Response](docs/Model/RedditPostsIdGet200Response.md)
- [RedditSubreddit](docs/Model/RedditSubreddit.md)
- [RedditSubredditsNameGet200Response](docs/Model/RedditSubredditsNameGet200Response.md)
- [RedditTrendingSearch](docs/Model/RedditTrendingSearch.md)
- [RedditTrendingSearchesGet200Response](docs/Model/RedditTrendingSearchesGet200Response.md)
- [RedditTrendingSearchesGet200ResponseData](docs/Model/RedditTrendingSearchesGet200ResponseData.md)
- [RedditUser](docs/Model/RedditUser.md)
- [RedditUsersUsernameGet200Response](docs/Model/RedditUsersUsernameGet200Response.md)
- [SeoAutocompleteLocation](docs/Model/SeoAutocompleteLocation.md)
- [SeoAutocompleteSuggestion](docs/Model/SeoAutocompleteSuggestion.md)
- [SeoBacklinkItem](docs/Model/SeoBacklinkItem.md)
- [SeoBacklinksAnchorItem](docs/Model/SeoBacklinksAnchorItem.md)
- [SeoBacklinksAnchorsPost200Response](docs/Model/SeoBacklinksAnchorsPost200Response.md)
- [SeoBacklinksAnchorsRequest](docs/Model/SeoBacklinksAnchorsRequest.md)
- [SeoBacklinksAnchorsRequestBacklinksFilters](docs/Model/SeoBacklinksAnchorsRequestBacklinksFilters.md)
- [SeoBacklinksAnchorsRequestFilters](docs/Model/SeoBacklinksAnchorsRequestFilters.md)
- [SeoBacklinksAnchorsResponse](docs/Model/SeoBacklinksAnchorsResponse.md)
- [SeoBacklinksBulkBacklinkItem](docs/Model/SeoBacklinksBulkBacklinkItem.md)
- [SeoBacklinksBulkBacklinksPost200Response](docs/Model/SeoBacklinksBulkBacklinksPost200Response.md)
- [SeoBacklinksBulkBacklinksRequest](docs/Model/SeoBacklinksBulkBacklinksRequest.md)
- [SeoBacklinksBulkBacklinksResponse](docs/Model/SeoBacklinksBulkBacklinksResponse.md)
- [SeoBacklinksBulkNewLostBacklinksItem](docs/Model/SeoBacklinksBulkNewLostBacklinksItem.md)
- [SeoBacklinksBulkNewLostBacklinksPost200Response](docs/Model/SeoBacklinksBulkNewLostBacklinksPost200Response.md)
- [SeoBacklinksBulkNewLostBacklinksRequest](docs/Model/SeoBacklinksBulkNewLostBacklinksRequest.md)
- [SeoBacklinksBulkNewLostBacklinksResponse](docs/Model/SeoBacklinksBulkNewLostBacklinksResponse.md)
- [SeoBacklinksBulkNewLostReferringDomainsItem](docs/Model/SeoBacklinksBulkNewLostReferringDomainsItem.md)
- [SeoBacklinksBulkNewLostReferringDomainsPost200Response](docs/Model/SeoBacklinksBulkNewLostReferringDomainsPost200Response.md)
- [SeoBacklinksBulkNewLostReferringDomainsRequest](docs/Model/SeoBacklinksBulkNewLostReferringDomainsRequest.md)
- [SeoBacklinksBulkNewLostReferringDomainsResponse](docs/Model/SeoBacklinksBulkNewLostReferringDomainsResponse.md)
- [SeoBacklinksBulkPageSummaryItem](docs/Model/SeoBacklinksBulkPageSummaryItem.md)
- [SeoBacklinksBulkPagesSummaryPost200Response](docs/Model/SeoBacklinksBulkPagesSummaryPost200Response.md)
- [SeoBacklinksBulkPagesSummaryRequest](docs/Model/SeoBacklinksBulkPagesSummaryRequest.md)
- [SeoBacklinksBulkPagesSummaryResponse](docs/Model/SeoBacklinksBulkPagesSummaryResponse.md)
- [SeoBacklinksBulkRankItem](docs/Model/SeoBacklinksBulkRankItem.md)
- [SeoBacklinksBulkRanksPost200Response](docs/Model/SeoBacklinksBulkRanksPost200Response.md)
- [SeoBacklinksBulkRanksRequest](docs/Model/SeoBacklinksBulkRanksRequest.md)
- [SeoBacklinksBulkRanksResponse](docs/Model/SeoBacklinksBulkRanksResponse.md)
- [SeoBacklinksBulkReferringDomainsItem](docs/Model/SeoBacklinksBulkReferringDomainsItem.md)
- [SeoBacklinksBulkReferringDomainsPost200Response](docs/Model/SeoBacklinksBulkReferringDomainsPost200Response.md)
- [SeoBacklinksBulkReferringDomainsRequest](docs/Model/SeoBacklinksBulkReferringDomainsRequest.md)
- [SeoBacklinksBulkReferringDomainsResponse](docs/Model/SeoBacklinksBulkReferringDomainsResponse.md)
- [SeoBacklinksBulkSpamScoreItem](docs/Model/SeoBacklinksBulkSpamScoreItem.md)
- [SeoBacklinksBulkSpamScorePost200Response](docs/Model/SeoBacklinksBulkSpamScorePost200Response.md)
- [SeoBacklinksBulkSpamScoreRequest](docs/Model/SeoBacklinksBulkSpamScoreRequest.md)
- [SeoBacklinksBulkSpamScoreResponse](docs/Model/SeoBacklinksBulkSpamScoreResponse.md)
- [SeoBacklinksCompetitorItem](docs/Model/SeoBacklinksCompetitorItem.md)
- [SeoBacklinksCompetitorsPost200Response](docs/Model/SeoBacklinksCompetitorsPost200Response.md)
- [SeoBacklinksCompetitorsRequest](docs/Model/SeoBacklinksCompetitorsRequest.md)
- [SeoBacklinksCompetitorsRequestFilters](docs/Model/SeoBacklinksCompetitorsRequestFilters.md)
- [SeoBacklinksCompetitorsResponse](docs/Model/SeoBacklinksCompetitorsResponse.md)
- [SeoBacklinksDomainIntersectionItem](docs/Model/SeoBacklinksDomainIntersectionItem.md)
- [SeoBacklinksDomainIntersectionPost200Response](docs/Model/SeoBacklinksDomainIntersectionPost200Response.md)
- [SeoBacklinksDomainIntersectionRequest](docs/Model/SeoBacklinksDomainIntersectionRequest.md)
- [SeoBacklinksDomainIntersectionRequestFilters](docs/Model/SeoBacklinksDomainIntersectionRequestFilters.md)
- [SeoBacklinksDomainIntersectionResponse](docs/Model/SeoBacklinksDomainIntersectionResponse.md)
- [SeoBacklinksDomainIntersectionTargetMetrics](docs/Model/SeoBacklinksDomainIntersectionTargetMetrics.md)
- [SeoBacklinksDomainIntersectionTargetMetricsMetrics](docs/Model/SeoBacklinksDomainIntersectionTargetMetricsMetrics.md)
- [SeoBacklinksDomainPageItem](docs/Model/SeoBacklinksDomainPageItem.md)
- [SeoBacklinksDomainPageSummaryItem](docs/Model/SeoBacklinksDomainPageSummaryItem.md)
- [SeoBacklinksDomainPagesPost200Response](docs/Model/SeoBacklinksDomainPagesPost200Response.md)
- [SeoBacklinksDomainPagesRequest](docs/Model/SeoBacklinksDomainPagesRequest.md)
- [SeoBacklinksDomainPagesRequestFilters](docs/Model/SeoBacklinksDomainPagesRequestFilters.md)
- [SeoBacklinksDomainPagesResponse](docs/Model/SeoBacklinksDomainPagesResponse.md)
- [SeoBacklinksDomainPagesSummaryPost200Response](docs/Model/SeoBacklinksDomainPagesSummaryPost200Response.md)
- [SeoBacklinksDomainPagesSummaryRequest](docs/Model/SeoBacklinksDomainPagesSummaryRequest.md)
- [SeoBacklinksDomainPagesSummaryRequestFilters](docs/Model/SeoBacklinksDomainPagesSummaryRequestFilters.md)
- [SeoBacklinksDomainPagesSummaryResponse](docs/Model/SeoBacklinksDomainPagesSummaryResponse.md)
- [SeoBacklinksHistoryItem](docs/Model/SeoBacklinksHistoryItem.md)
- [SeoBacklinksHistoryPost200Response](docs/Model/SeoBacklinksHistoryPost200Response.md)
- [SeoBacklinksHistoryRequest](docs/Model/SeoBacklinksHistoryRequest.md)
- [SeoBacklinksHistoryResponse](docs/Model/SeoBacklinksHistoryResponse.md)
- [SeoBacklinksListPost200Response](docs/Model/SeoBacklinksListPost200Response.md)
- [SeoBacklinksListRequest](docs/Model/SeoBacklinksListRequest.md)
- [SeoBacklinksListRequestFilters](docs/Model/SeoBacklinksListRequestFilters.md)
- [SeoBacklinksListResponse](docs/Model/SeoBacklinksListResponse.md)
- [SeoBacklinksPageIntersectionItem](docs/Model/SeoBacklinksPageIntersectionItem.md)
- [SeoBacklinksPageIntersectionPost200Response](docs/Model/SeoBacklinksPageIntersectionPost200Response.md)
- [SeoBacklinksPageIntersectionRequest](docs/Model/SeoBacklinksPageIntersectionRequest.md)
- [SeoBacklinksPageIntersectionRequestFilters](docs/Model/SeoBacklinksPageIntersectionRequestFilters.md)
- [SeoBacklinksPageIntersectionResponse](docs/Model/SeoBacklinksPageIntersectionResponse.md)
- [SeoBacklinksPageIntersectionTargetLinks](docs/Model/SeoBacklinksPageIntersectionTargetLinks.md)
- [SeoBacklinksRankScale](docs/Model/SeoBacklinksRankScale.md)
- [SeoBacklinksReferringDomainsPost200Response](docs/Model/SeoBacklinksReferringDomainsPost200Response.md)
- [SeoBacklinksReferringNetworkItem](docs/Model/SeoBacklinksReferringNetworkItem.md)
- [SeoBacklinksReferringNetworksPost200Response](docs/Model/SeoBacklinksReferringNetworksPost200Response.md)
- [SeoBacklinksReferringNetworksRequest](docs/Model/SeoBacklinksReferringNetworksRequest.md)
- [SeoBacklinksReferringNetworksRequestFilters](docs/Model/SeoBacklinksReferringNetworksRequestFilters.md)
- [SeoBacklinksReferringNetworksResponse](docs/Model/SeoBacklinksReferringNetworksResponse.md)
- [SeoBacklinksStatusType](docs/Model/SeoBacklinksStatusType.md)
- [SeoBacklinksSummaryPost200Response](docs/Model/SeoBacklinksSummaryPost200Response.md)
- [SeoBacklinksSummaryRequest](docs/Model/SeoBacklinksSummaryRequest.md)
- [SeoBacklinksSummaryResponse](docs/Model/SeoBacklinksSummaryResponse.md)
- [SeoBacklinksTimeseriesItem](docs/Model/SeoBacklinksTimeseriesItem.md)
- [SeoBacklinksTimeseriesNewLostItem](docs/Model/SeoBacklinksTimeseriesNewLostItem.md)
- [SeoBacklinksTimeseriesNewLostPost200Response](docs/Model/SeoBacklinksTimeseriesNewLostPost200Response.md)
- [SeoBacklinksTimeseriesNewLostRequest](docs/Model/SeoBacklinksTimeseriesNewLostRequest.md)
- [SeoBacklinksTimeseriesNewLostResponse](docs/Model/SeoBacklinksTimeseriesNewLostResponse.md)
- [SeoBacklinksTimeseriesPost200Response](docs/Model/SeoBacklinksTimeseriesPost200Response.md)
- [SeoBacklinksTimeseriesRequest](docs/Model/SeoBacklinksTimeseriesRequest.md)
- [SeoBacklinksTimeseriesResponse](docs/Model/SeoBacklinksTimeseriesResponse.md)
- [SeoBacklinksView](docs/Model/SeoBacklinksView.md)
- [SeoBulkTrafficItem](docs/Model/SeoBulkTrafficItem.md)
- [SeoBulkTrafficLocation](docs/Model/SeoBulkTrafficLocation.md)
- [SeoBulkTrafficRequest](docs/Model/SeoBulkTrafficRequest.md)
- [SeoBulkTrafficResponse](docs/Model/SeoBulkTrafficResponse.md)
- [SeoCompetitorDomainItem](docs/Model/SeoCompetitorDomainItem.md)
- [SeoCompetitorDomainItemFullDomainMetrics](docs/Model/SeoCompetitorDomainItemFullDomainMetrics.md)
- [SeoCompetitorDomainItemMetrics](docs/Model/SeoCompetitorDomainItemMetrics.md)
- [SeoCompetitorsBulkTrafficPost200Response](docs/Model/SeoCompetitorsBulkTrafficPost200Response.md)
- [SeoCompetitorsDomainIntersectionPost200Response](docs/Model/SeoCompetitorsDomainIntersectionPost200Response.md)
- [SeoCompetitorsDomainLocation](docs/Model/SeoCompetitorsDomainLocation.md)
- [SeoCompetitorsDomainPost200Response](docs/Model/SeoCompetitorsDomainPost200Response.md)
- [SeoCompetitorsDomainRankOverviewPost200Response](docs/Model/SeoCompetitorsDomainRankOverviewPost200Response.md)
- [SeoCompetitorsDomainRequest](docs/Model/SeoCompetitorsDomainRequest.md)
- [SeoCompetitorsDomainResponse](docs/Model/SeoCompetitorsDomainResponse.md)
- [SeoCompetitorsHistoricalBulkTrafficPost200Response](docs/Model/SeoCompetitorsHistoricalBulkTrafficPost200Response.md)
- [SeoCompetitorsHistoricalRankOverviewPost200Response](docs/Model/SeoCompetitorsHistoricalRankOverviewPost200Response.md)
- [SeoCompetitorsHistoricalSerpsPost200Response](docs/Model/SeoCompetitorsHistoricalSerpsPost200Response.md)
- [SeoCompetitorsPageIntersectionPost200Response](docs/Model/SeoCompetitorsPageIntersectionPost200Response.md)
- [SeoCompetitorsRankedKeywordsPost200Response](docs/Model/SeoCompetitorsRankedKeywordsPost200Response.md)
- [SeoCompetitorsRelevantPagesPost200Response](docs/Model/SeoCompetitorsRelevantPagesPost200Response.md)
- [SeoCompetitorsSerpPost200Response](docs/Model/SeoCompetitorsSerpPost200Response.md)
- [SeoCompetitorsSubdomainsPost200Response](docs/Model/SeoCompetitorsSubdomainsPost200Response.md)
- [SeoDomainIntersectionItem](docs/Model/SeoDomainIntersectionItem.md)
- [SeoDomainIntersectionItemSecondDomain](docs/Model/SeoDomainIntersectionItemSecondDomain.md)
- [SeoDomainIntersectionLocation](docs/Model/SeoDomainIntersectionLocation.md)
- [SeoDomainIntersectionRequest](docs/Model/SeoDomainIntersectionRequest.md)
- [SeoDomainIntersectionResponse](docs/Model/SeoDomainIntersectionResponse.md)
- [SeoDomainMetricGroup](docs/Model/SeoDomainMetricGroup.md)
- [SeoDomainMetrics](docs/Model/SeoDomainMetrics.md)
- [SeoDomainMetricsPaid](docs/Model/SeoDomainMetricsPaid.md)
- [SeoDomainMetricsView](docs/Model/SeoDomainMetricsView.md)
- [SeoDomainRankOverviewLocation](docs/Model/SeoDomainRankOverviewLocation.md)
- [SeoDomainRankOverviewRequest](docs/Model/SeoDomainRankOverviewRequest.md)
- [SeoDomainRankOverviewResponse](docs/Model/SeoDomainRankOverviewResponse.md)
- [SeoHistoricalBulkTrafficItem](docs/Model/SeoHistoricalBulkTrafficItem.md)
- [SeoHistoricalBulkTrafficLocation](docs/Model/SeoHistoricalBulkTrafficLocation.md)
- [SeoHistoricalBulkTrafficRequest](docs/Model/SeoHistoricalBulkTrafficRequest.md)
- [SeoHistoricalBulkTrafficResponse](docs/Model/SeoHistoricalBulkTrafficResponse.md)
- [SeoHistoricalMetricPeriod](docs/Model/SeoHistoricalMetricPeriod.md)
- [SeoHistoricalRankItem](docs/Model/SeoHistoricalRankItem.md)
- [SeoHistoricalRankOverviewLocation](docs/Model/SeoHistoricalRankOverviewLocation.md)
- [SeoHistoricalRankOverviewRequest](docs/Model/SeoHistoricalRankOverviewRequest.md)
- [SeoHistoricalRankOverviewResponse](docs/Model/SeoHistoricalRankOverviewResponse.md)
- [SeoHistoricalSerpItem](docs/Model/SeoHistoricalSerpItem.md)
- [SeoHistoricalSerpsLocation](docs/Model/SeoHistoricalSerpsLocation.md)
- [SeoHistoricalSerpsRequest](docs/Model/SeoHistoricalSerpsRequest.md)
- [SeoHistoricalSerpsResponse](docs/Model/SeoHistoricalSerpsResponse.md)
- [SeoKeywordAutocompleteRequest](docs/Model/SeoKeywordAutocompleteRequest.md)
- [SeoKeywordAutocompleteResponse](docs/Model/SeoKeywordAutocompleteResponse.md)
- [SeoKeywordDifficultyItem](docs/Model/SeoKeywordDifficultyItem.md)
- [SeoKeywordDifficultyLocation](docs/Model/SeoKeywordDifficultyLocation.md)
- [SeoKeywordDifficultyRequest](docs/Model/SeoKeywordDifficultyRequest.md)
- [SeoKeywordDifficultyResponse](docs/Model/SeoKeywordDifficultyResponse.md)
- [SeoKeywordHistoryItem](docs/Model/SeoKeywordHistoryItem.md)
- [SeoKeywordHistoryLocation](docs/Model/SeoKeywordHistoryLocation.md)
- [SeoKeywordHistoryPoint](docs/Model/SeoKeywordHistoryPoint.md)
- [SeoKeywordHistoryRequest](docs/Model/SeoKeywordHistoryRequest.md)
- [SeoKeywordHistoryResponse](docs/Model/SeoKeywordHistoryResponse.md)
- [SeoKeywordIdeasLocation](docs/Model/SeoKeywordIdeasLocation.md)
- [SeoKeywordIdeasRequest](docs/Model/SeoKeywordIdeasRequest.md)
- [SeoKeywordIdeasResponse](docs/Model/SeoKeywordIdeasResponse.md)
- [SeoKeywordIntentEntry](docs/Model/SeoKeywordIntentEntry.md)
- [SeoKeywordIntentItem](docs/Model/SeoKeywordIntentItem.md)
- [SeoKeywordIntentRequest](docs/Model/SeoKeywordIntentRequest.md)
- [SeoKeywordIntentResponse](docs/Model/SeoKeywordIntentResponse.md)
- [SeoKeywordItem](docs/Model/SeoKeywordItem.md)
- [SeoKeywordMonthlySearch](docs/Model/SeoKeywordMonthlySearch.md)
- [SeoKeywordOverviewLocation](docs/Model/SeoKeywordOverviewLocation.md)
- [SeoKeywordOverviewRequest](docs/Model/SeoKeywordOverviewRequest.md)
- [SeoKeywordOverviewResponse](docs/Model/SeoKeywordOverviewResponse.md)
- [SeoKeywordSearchVolumeTrend](docs/Model/SeoKeywordSearchVolumeTrend.md)
- [SeoKeywordSuggestionsLocation](docs/Model/SeoKeywordSuggestionsLocation.md)
- [SeoKeywordSuggestionsRequest](docs/Model/SeoKeywordSuggestionsRequest.md)
- [SeoKeywordSuggestionsResponse](docs/Model/SeoKeywordSuggestionsResponse.md)
- [SeoKeywordView](docs/Model/SeoKeywordView.md)
- [SeoKeywordsAutocompletePost200Response](docs/Model/SeoKeywordsAutocompletePost200Response.md)
- [SeoKeywordsDifficultyPost200Response](docs/Model/SeoKeywordsDifficultyPost200Response.md)
- [SeoKeywordsForSiteLocation](docs/Model/SeoKeywordsForSiteLocation.md)
- [SeoKeywordsForSitePost200Response](docs/Model/SeoKeywordsForSitePost200Response.md)
- [SeoKeywordsForSiteRequest](docs/Model/SeoKeywordsForSiteRequest.md)
- [SeoKeywordsForSiteResponse](docs/Model/SeoKeywordsForSiteResponse.md)
- [SeoKeywordsHistoryPost200Response](docs/Model/SeoKeywordsHistoryPost200Response.md)
- [SeoKeywordsIdeasPost200Response](docs/Model/SeoKeywordsIdeasPost200Response.md)
- [SeoKeywordsIntentPost200Response](docs/Model/SeoKeywordsIntentPost200Response.md)
- [SeoKeywordsOverviewPost200Response](docs/Model/SeoKeywordsOverviewPost200Response.md)
- [SeoKeywordsRelatedPost200Response](docs/Model/SeoKeywordsRelatedPost200Response.md)
- [SeoKeywordsSuggestionsPost200Response](docs/Model/SeoKeywordsSuggestionsPost200Response.md)
- [SeoPageIntersectionItem](docs/Model/SeoPageIntersectionItem.md)
- [SeoPageIntersectionLocation](docs/Model/SeoPageIntersectionLocation.md)
- [SeoPageIntersectionRequest](docs/Model/SeoPageIntersectionRequest.md)
- [SeoPageIntersectionResponse](docs/Model/SeoPageIntersectionResponse.md)
- [SeoRankedKeywordItem](docs/Model/SeoRankedKeywordItem.md)
- [SeoRankedKeywordsLocation](docs/Model/SeoRankedKeywordsLocation.md)
- [SeoRankedKeywordsRequest](docs/Model/SeoRankedKeywordsRequest.md)
- [SeoRankedKeywordsResponse](docs/Model/SeoRankedKeywordsResponse.md)
- [SeoReferringDomainItem](docs/Model/SeoReferringDomainItem.md)
- [SeoReferringDomainsRequest](docs/Model/SeoReferringDomainsRequest.md)
- [SeoReferringDomainsRequestFilters](docs/Model/SeoReferringDomainsRequestFilters.md)
- [SeoReferringDomainsResponse](docs/Model/SeoReferringDomainsResponse.md)
- [SeoRelatedKeywordItem](docs/Model/SeoRelatedKeywordItem.md)
- [SeoRelatedKeywordsLocation](docs/Model/SeoRelatedKeywordsLocation.md)
- [SeoRelatedKeywordsRequest](docs/Model/SeoRelatedKeywordsRequest.md)
- [SeoRelatedKeywordsResponse](docs/Model/SeoRelatedKeywordsResponse.md)
- [SeoRelevantPageItem](docs/Model/SeoRelevantPageItem.md)
- [SeoRelevantPageItemMetrics](docs/Model/SeoRelevantPageItemMetrics.md)
- [SeoRelevantPagesLocation](docs/Model/SeoRelevantPagesLocation.md)
- [SeoRelevantPagesRequest](docs/Model/SeoRelevantPagesRequest.md)
- [SeoRelevantPagesResponse](docs/Model/SeoRelevantPagesResponse.md)
- [SeoSerpCompetitor](docs/Model/SeoSerpCompetitor.md)
- [SeoSerpCompetitorItem](docs/Model/SeoSerpCompetitorItem.md)
- [SeoSerpCompetitorsLocation](docs/Model/SeoSerpCompetitorsLocation.md)
- [SeoSerpCompetitorsRequest](docs/Model/SeoSerpCompetitorsRequest.md)
- [SeoSerpCompetitorsResponse](docs/Model/SeoSerpCompetitorsResponse.md)
- [SeoSerpElement](docs/Model/SeoSerpElement.md)
- [SeoSerpLocation](docs/Model/SeoSerpLocation.md)
- [SeoSerpOs](docs/Model/SeoSerpOs.md)
- [SeoSerpPost200Response](docs/Model/SeoSerpPost200Response.md)
- [SeoSerpQuestion](docs/Model/SeoSerpQuestion.md)
- [SeoSerpRankWindow](docs/Model/SeoSerpRankWindow.md)
- [SeoSerpRequest](docs/Model/SeoSerpRequest.md)
- [SeoSerpResponse](docs/Model/SeoSerpResponse.md)
- [SeoSerpResult](docs/Model/SeoSerpResult.md)
- [SeoSerpResultRef](docs/Model/SeoSerpResultRef.md)
- [SeoSerpSummary](docs/Model/SeoSerpSummary.md)
- [SeoSerpTarget](docs/Model/SeoSerpTarget.md)
- [SeoSerpTargetElementType](docs/Model/SeoSerpTargetElementType.md)
- [SeoSerpTargetMatch](docs/Model/SeoSerpTargetMatch.md)
- [SeoSerpTargetSearchMode](docs/Model/SeoSerpTargetSearchMode.md)
- [SeoSerpView](docs/Model/SeoSerpView.md)
- [SeoSerpViewport](docs/Model/SeoSerpViewport.md)
- [SeoSubdomainItem](docs/Model/SeoSubdomainItem.md)
- [SeoSubdomainItemMetrics](docs/Model/SeoSubdomainItemMetrics.md)
- [SeoSubdomainsLocation](docs/Model/SeoSubdomainsLocation.md)
- [SeoSubdomainsRequest](docs/Model/SeoSubdomainsRequest.md)
- [SeoSubdomainsResponse](docs/Model/SeoSubdomainsResponse.md)
- [SerpListDevice](docs/Model/SerpListDevice.md)
- [SerpListElement](docs/Model/SerpListElement.md)
- [SerpListLocation](docs/Model/SerpListLocation.md)
- [SerpListOs](docs/Model/SerpListOs.md)
- [SerpListView](docs/Model/SerpListView.md)
- [ThreadsPost](docs/Model/ThreadsPost.md)
- [ThreadsPostUser](docs/Model/ThreadsPostUser.md)
- [ThreadsSearchProfilesGet200Response](docs/Model/ThreadsSearchProfilesGet200Response.md)
- [ThreadsSearchProfilesGet200ResponseData](docs/Model/ThreadsSearchProfilesGet200ResponseData.md)
- [ThreadsSearchRecentGet200Response](docs/Model/ThreadsSearchRecentGet200Response.md)
- [ThreadsUser](docs/Model/ThreadsUser.md)
- [ThreadsUsersUsernameGet200Response](docs/Model/ThreadsUsersUsernameGet200Response.md)
- [TiktokFeedRecommendedPost200Response](docs/Model/TiktokFeedRecommendedPost200Response.md)
- [TiktokFeedRecommendedPost200ResponseData](docs/Model/TiktokFeedRecommendedPost200ResponseData.md)
- [TiktokFeedRecommendedPostRequest](docs/Model/TiktokFeedRecommendedPostRequest.md)
- [TiktokHashtagsIdGet200Response](docs/Model/TiktokHashtagsIdGet200Response.md)
- [TiktokHashtagsIdVideosGet200Response](docs/Model/TiktokHashtagsIdVideosGet200Response.md)
- [TiktokMusicIdGet200Response](docs/Model/TiktokMusicIdGet200Response.md)
- [TiktokSearchHashtagsGet200Response](docs/Model/TiktokSearchHashtagsGet200Response.md)
- [TiktokSearchUsersGet200Response](docs/Model/TiktokSearchUsersGet200Response.md)
- [TiktokUsersIdGet200Response](docs/Model/TiktokUsersIdGet200Response.md)
- [TiktokUsersResolveGet200Response](docs/Model/TiktokUsersResolveGet200Response.md)
- [TiktokUsersResolveGet200ResponseData](docs/Model/TiktokUsersResolveGet200ResponseData.md)
- [TiktokVideosBatchPostRequest](docs/Model/TiktokVideosBatchPostRequest.md)
- [TiktokVideosIdCommentsCommentIdRepliesGet200Response](docs/Model/TiktokVideosIdCommentsCommentIdRepliesGet200Response.md)
- [TiktokVideosIdGet200Response](docs/Model/TiktokVideosIdGet200Response.md)
- [TwitterArticle](docs/Model/TwitterArticle.md)
- [TwitterAutocompleteResult](docs/Model/TwitterAutocompleteResult.md)
- [TwitterAutocompleteResultTopicsInner](docs/Model/TwitterAutocompleteResultTopicsInner.md)
- [TwitterRelationship](docs/Model/TwitterRelationship.md)
- [TwitterTranslation](docs/Model/TwitterTranslation.md)
- [User](docs/Model/User.md)
- [Video](docs/Model/Video.md)
- [XAutocompleteGet200Response](docs/Model/XAutocompleteGet200Response.md)
- [XCommunitiesIdAboutGet200Response](docs/Model/XCommunitiesIdAboutGet200Response.md)
- [XCommunitiesIdGet200Response](docs/Model/XCommunitiesIdGet200Response.md)
- [XCommunitiesIdMemberSearchGet200Response](docs/Model/XCommunitiesIdMemberSearchGet200Response.md)
- [XCommunitiesSearchGet200Response](docs/Model/XCommunitiesSearchGet200Response.md)
- [XCommunity](docs/Model/XCommunity.md)
- [XFriendshipsShowGet200Response](docs/Model/XFriendshipsShowGet200Response.md)
- [XList](docs/Model/XList.md)
- [XListsSearchGet200Response](docs/Model/XListsSearchGet200Response.md)
- [XMedia](docs/Model/XMedia.md)
- [XMediaVariantsInner](docs/Model/XMediaVariantsInner.md)
- [XPublicMetrics](docs/Model/XPublicMetrics.md)
- [XTrend](docs/Model/XTrend.md)
- [XTrendsByWoeidWoeidGet200Response](docs/Model/XTrendsByWoeidWoeidGet200Response.md)
- [XTweet](docs/Model/XTweet.md)
- [XTweetAttachments](docs/Model/XTweetAttachments.md)
- [XTweetsGet200Response](docs/Model/XTweetsGet200Response.md)
- [XTweetsIdArticleGet200Response](docs/Model/XTweetsIdArticleGet200Response.md)
- [XTweetsIdGet200Response](docs/Model/XTweetsIdGet200Response.md)
- [XTweetsIdTranslationGet200Response](docs/Model/XTweetsIdTranslationGet200Response.md)
- [XUser](docs/Model/XUser.md)
- [XUsersByGet200Response](docs/Model/XUsersByGet200Response.md)
- [XUsersIdFollowersIdsGet200Response](docs/Model/XUsersIdFollowersIdsGet200Response.md)
- [XUsersIdGet200Response](docs/Model/XUsersIdGet200Response.md)
- [YouTubeChannel](docs/Model/YouTubeChannel.md)
- [YouTubeVideo](docs/Model/YouTubeVideo.md)
- [YouTubeVideoPreview](docs/Model/YouTubeVideoPreview.md)
- [YoutubeChannelsChannelIdGet200Response](docs/Model/YoutubeChannelsChannelIdGet200Response.md)
- [YoutubeChannelsChannelIdShortsGet200Response](docs/Model/YoutubeChannelsChannelIdShortsGet200Response.md)
- [YoutubeResolveChannelIdGet200Response](docs/Model/YoutubeResolveChannelIdGet200Response.md)
- [YoutubeResolveChannelIdGet200ResponseData](docs/Model/YoutubeResolveChannelIdGet200ResponseData.md)
- [YoutubeTrendingGet200Response](docs/Model/YoutubeTrendingGet200Response.md)
- [YoutubeTrendingGet200ResponseData](docs/Model/YoutubeTrendingGet200ResponseData.md)
- [YoutubeVideosVideoIdGet200Response](docs/Model/YoutubeVideosVideoIdGet200Response.md)

## Authorization

Authentication schemes defined for the API:
### bearerAuth

- **Type**: Bearer authentication

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author

support@unifapi.com

## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `0.0.1`
    - Package version: `0.1.0`
    - Generator version: `7.10.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
