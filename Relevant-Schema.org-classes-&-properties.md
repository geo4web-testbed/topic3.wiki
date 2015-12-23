# Relevant Schema.org classes & properties

## PostalAddress
- addressCountry **ISO 3166-1 alpha-2 country code** (http://en.wikipedia.org/wiki/ISO_3166-1)
- addressLocality **string**
- addressRegion **string**
- postOfficeBoxNumber **string**
- postalCode **string**

## Place
- geo **GeoCoordinates**

## GeoCoordinates
- address **string/PostalAddress**
- addressCountry **ISO 3166-1 alpha-2 country code** (http://en.wikipedia.org/wiki/ISO_3166-1)
- latitude **float** (WGS 84)
- longitude **float** (WGS 84)
- postalCode **string** (in combination with addressCountry)

## Geoshape
- address **string/PostalAddress**
- addressCountry **ISO 3166-1 alpha-2 country code** (http://en.wikipedia.org/wiki/ISO_3166-1)
- box **lat1,lon1 lat2,lon2** (1 = lower left, 2 = upper right)
- line **lat1,lon1 lat2,lon2 latN,lonN**
- polygon **lat1,lon1 lat2,lon2 lat3,lon3 latN,lonN lat1,lon1**

  ## GeoCircle
  - geoMidpoint	**GeoCoordinates**
  - geoRadius:	**integer/float** (meters) or **Distance** (integer/float km)
