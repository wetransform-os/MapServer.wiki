For INSPIRE Orthoimagery and Elevation datasets, additional layer metadata configuration options are available to control the `metadata` element of the `RectifiedGridCoverage` GML snippet that is served by WCS 2.0 in multipart `GetCoverage` requests.

For metadata options that are available to control the INSPIRE-specific extensions to the WCS Capabilities documents, you can refer to [this section of the MapServer documentation](https://mapserver.org/ogc/inspire.html#provision-of-inspire-specific-metadata).

## Orthoimage

Example for the GML part of a mulitpart Orthoimage `GetCoverage` request (abridged):

```
<gmlcov:RectifiedGridCoverage xmlns:wcs="http://www.opengis.net/wcs/2.0" xmlns:ows="http://www.opengis.net/ows/2.0" xmlns:ogc="http://www.opengis.net/ogc" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:gml="http://www.opengis.net/gml/3.2" xmlns:gmlcov="http://www.opengis.net/gmlcov/1.0" xmlns:swe="http://www.opengis.net/swe/2.0" xsi:schemaLocation="http://www.opengis.net/wcs/2.0 http://schemas.opengis.net/wcs/2.0/wcsAll.xsd http://www.opengis.net/gmlcov/1.0 http://schemas.opengis.net/gmlcov/1.0/gmlcovAll.xsd" gml:id="inspire_example">
  <!-- ... -->
  <gmlcov:metadata>
    <gmlcov:Extension>
      <oi-covmd:OrthoimageCoverageMetadata xmlns:ad="http://inspire.ec.europa.eu/schemas/ad/4.0" xmlns:base="http://inspire.ec.europa.eu/schemas/base/3.3" xmlns:base2="http://inspire.ec.europa.eu/schemas/base2/2.0" xmlns:oi-covmd="http://inspire.ec.europa.eu/schemas/oi-covmd/4.0" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmd="http://www.isotc211.org/2005/gmd" xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/oi-covmd/4.0 http://build-artifacts.wetransform.to/schemas/inspire/oi-covmd/OrthoimageryMetadata.xsd">
        <oi-covmd:inspireId>
          <base:Identifier>
            <base:localId>OrthoimageCoverage_inspire_example</base:localId>
            <base:namespace>http://www.example.org/inspire</base:namespace>
          </base:Identifier>
        </oi-covmd:inspireId>
        <oi-covmd:domainExtent>
          <!-- filled automatically from layer -->
        </oi-covmd:domainExtent>
        <oi-covmd:footprint xsi:nil="true" nilReason="other:unpopulated"/>
        <oi-covmd:interpolationType xlink:href="http://inspire.ec.europa.eu/codelist/InterpolationMethodValue/nearestNeighbour"/>
        <oi-covmd:name>inspire_example</oi-covmd:name>
        <oi-covmd:phenomenonTime>
          <gml:TimePeriod>
            <gml:beginPosition>2018-04-04T00:00:00+02:00</gml:beginPosition>
            <gml:endPosition>2018-04-05T23:59:59+02:00</gml:endPosition>
          </gml:TimePeriod>
        </oi-covmd:phenomenonTime>
        <oi-covmd:beginLifespanVersion>2018-01-01T00:00:00+01:00</oi-covmd:beginLifespanVersion>
        <oi-covmd:endLifespanVersion>2018-12-31T23:59:00+01:00</oi-covmd:endLifespanVersion>
      </oi-covmd:OrthoimageCoverageMetadata>
    </gmlcov:Extension>
  </gmlcov:metadata>
</gmlcov:OrthoimageCoverageMetadata>
```

The following settings for Map file `METADATA` sections are available:

| Metadata setting | Function |
| ---------------- | -------- |
| `wcs:CoverageId` | context of element `gmlcov:RectifiedGridCoverage/@gml:id` |
| `wcs_begin_lifespan_version` | content for element `gmlcov:metadata/gmlcov:Extension/oi-covmd:OrthoimageCoverageMetadata/oi-covmd:beginLifespanVersion` |
| `wcs_end_lifespan_version` | content for element `gmlcov:metadata/gmlcov:Extension/oi-covmd:OrthoimageCoverageMetadata/oi-covmd:endLifespanVersion` |
| `wcs_inspireId_localId` | content for element `gmlcov:metadata/gmlcov:Extension/oi-covmd:OrthoimageCoverageMetadata/oi-covmd:inspireId/base:Identifier/base:localId` |
| `wcs_inspireId_namespace` | content for element `gmlcov:metadata/gmlcov:Extension/oi-covmd:OrthoimageCoverageMetadata/oi-covmd:inspireId/base:Identifier/base:namespace` |
| `wcs_orthoimagery_metadata_namespace` | Namespace URL of the metadata schema |
| `wcs_orthoimagery_metadata_schemalocation` | Schema location of the metadata schema |
| `wcs_orthoimagery_phenomenonTime_start` | content for element `gmlcov:metadata/gmlcov:Extension/oi-covmd:OrthoimageCoverageMetadata/oi-covmd:phenonmenonTime/gml:TimePeriod/gml:beginPosition` |
| `wcs_orthoimagery_phenomenonTime_end` | content for element `gmlcov:metadata/gmlcov:Extension/oi-covmd:OrthoimageCoverageMetadata/oi-covmd:phenonmenonTime/gml:TimePeriod/gml:endPosition` |
| `wcs_coverage_type` | Name of the Coverage feature type. Must be `OrthoimageCoverage` for INSPIRE OI data |

Additionally, the layer name (`NAME` option of the `LAYER` definition in the Map file) is used to fill the `oi-covmd:name` element.

Example for a complete `LAYER` section in the Map file:

```
LAYER
    NAME "inspire_example"
    STATUS ON
    TYPE RASTER
    DUMP TRUE
    TILEINDEX "/data/example.shp"
    TILEITEM "LOCATION"
    PROJECTION
      "init=epsg:31466"
    END

    METADATA
      "wcs:CoverageId"                           "inspire_example"
      "wcs_begin_lifespan_version"               "2018-01-01T01:00:00+01:00"
      "wcs_end_lifespan_version"                 "2018-12-31T23:59:00+01:00"
      "wcs_inspireId_localId"                    "OrthoimageCoverage_inspire_example"
      "wcs_inspireId_namespace"                  "http://www.example.org/inspire"
      "wcs_orthoimagery_metadata_namespace"      "http://inspire.ec.europa.eu/schemas/oi-covmd/4.0"
      "wcs_orthoimagery_metadata_schemalocation" "http://build-artifacts.wetransform.to/schemas/inspire/oi-covmd/OrthoimageryMetadata.xsd"
      "wcs_orthoimagery_phenomenonTime_start"    "2018-01-01T00:00:00+01:00"
      "wcs_orthoimagery_phenomenonTime_end"      "2018-12-31T23:59:59+01:00"
      "wcs_coverage_type"                        "OrthoimageCoverage"
      "wcs_enable_request"                       "GetCapabilities GetCoverage"
      "wcs_label"                                "INSPIRE OI WCS Example"
      "ows_srs"                                  "EPSG:31466 EPSG:4326"
      "ows_extent"                               "2574000 5465999 2576000 5467999"
      "wcs_resolution"                           "1 1"
      "wcs_bandcount"                            "3"
      "wcs_formats"                              "GEOTIFF_RGB"
    END
  END
```

## Elevation

Example for the GML part of a mulitpart Orthoimage `GetCoverage` request (abridged):

```
<gmlcov:RectifiedGridCoverage xmlns:wcs="http://www.opengis.net/wcs/2.0" xmlns:ows="http://www.opengis.net/ows/2.0" xmlns:ogc="http://www.opengis.net/ogc" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xlink="http://www.w3.org/1999/xlink" xmlns:gml="http://www.opengis.net/gml/3.2" xmlns:gmlcov="http://www.opengis.net/gmlcov/1.0" xmlns:swe="http://www.opengis.net/swe/2.0" xsi:schemaLocation="http://www.opengis.net/wcs/2.0 http://schemas.opengis.net/wcs/2.0/wcsAll.xsd http://www.opengis.net/gmlcov/1.0 http://schemas.opengis.net/gmlcov/1.0/gmlcovAll.xsd" gml:id="inspire_el_example">
  <!-- ... -->
  <gmlcov:metadata>
    <gmlcov:Extension>
      <el-covmd:ElevationGridCoverageMetadata xmlns:ad="http://inspire.ec.europa.eu/schemas/ad/4.0" xmlns:base="http://inspire.ec.europa.eu/schemas/base/3.3" xmlns:base2="http://inspire.ec.europa.eu/schemas/base2/2.0" xmlns:el-covmd="http://inspire.ec.europa.eu/schemas/el-covmd/4.0" xmlns:gco="http://www.isotc211.org/2005/gco" xmlns:gmd="http://www.isotc211.org/2005/gmd" xsi:schemaLocation="http://inspire.ec.europa.eu/schemas/el-covmd/4.0 http://schema.datacove.eu/ElevationGridCoverageMetadata.xsd">
        <el-covmd:beginLifespanVersion>2020-10-13T00:00:00Z</el-covmd:beginLifespanVersion>
        <el-covmd:domainExtent>
          <!-- filled automatically from layer -->
        </el-covmd:domainExtent>
        <el-covmd:endLifespanVersion>2021-12-31T00:00:00Z</el-covmd:endLifespanVersion>
        <el-covmd:inspireId>
          <base:Identifier>
            <base:localId>ElevationGridCoverage_inspire_el_example</base:localId>
            <base:namespace>http://www.example.org/inspire</base:namespace>
          </base:Identifier>
        </el-covmd:inspireId>
        <el-covmd:propertyType>depth</el-covmd:propertyType>
        <el-covmd:surfaceType>DTM</el-covmd:surfaceType>
      </el-covmd:ElevationGridCoverageMetadata>
    </gmlcov:Extension>
  </gmlcov:metadata>
</gmlcov:RectifiedGridCoverage>
```

The following settings for Map file `METADATA` sections are available:

| Metadata setting | Function |
| ---------------- | -------- |
| `wcs:CoverageId` | context of element `gmlcov:RectifiedGridCoverage/@gml:id` |
| `wcs_begin_lifespan_version` | content for element `gmlcov:metadata/gmlcov:Extension/el-covmd:ElevationGridCoverageMetadata/el-covmd:beginLifespanVersion` |
| `wcs_end_lifespan_version` | content for element `gmlcov:metadata/gmlcov:Extension/el-covmd:ElevationGridCoverageMetadata/el-covmd:endLifespanVersion` |
| `wcs_inspireId_localId` | content for element `gmlcov:metadata/gmlcov:Extension/el-covmd:ElevationGridCoverageMetadata/el-covmd:inspireId/base:Identifier/base:localId` |
| `wcs_inspireId_namespace` | content for element `gmlcov:metadata/gmlcov:Extension/el-covmd:ElevationGridCoverageMetadata/el-covmd:inspireId/base:Identifier/base:namespace` |
| `wcs_elevation_metadata_namespace` | Namespace URL of the metadata schema |
| `wcs_elevation_metadata_schemalocation` | Schema location of the metadata schema |
| `wcs_elevation_surfaceType` | must be either `DSM` or `DTM`, content for element `gmlcov:metadata/gmlcov:Extension/el-covmd:ElevationGridCoverageMetadata/el-covmd:surfaceType` |
| `wcs_elevation_propertyType` | must be either `height` or `depth`, content for element `gmlcov:metadata/gmlcov:Extension/el-covmd:ElevationGridCoverageMetadata/el-covmd:propertyType` |
| `wcs_coverage_type` | Name of the Coverage feature type. Must be `ElevationGridCoverage` for INSPIRE EL data |

Additionally, the layer name (`NAME` option of the `LAYER` definition in the Map file) is used to fill the `el-covmd:name` element.

Example for a complete `LAYER` section in the Map file:

```
LAYER
    NAME "inspire_el_example"
    STATUS ON
    TYPE RASTER
    DUMP TRUE
    TILEINDEX "/data/el_example.shp"
    TILEITEM "LOCATION"
    PROJECTION
      "init=epsg:31466"
    END

    METADATA
      "wcs:CoverageId"                        "inspire_el_example"
      "wcs_begin_lifespan_version"            "2020-10-13T00:00:00Z"
      "wcs_end_lifespan_version"              "2021-12-31T00:00:00Z"
      "wcs_inspireId_localId"                 "ElevationGridCoverage_inspire_el_example"
      "wcs_inspireId_namespace"               "http://www.example.org/inspire"
      "wcs_elevation_metadata_namespace"      "http://inspire.ec.europa.eu/schemas/el-covmd/4.0"
      "wcs_elevation_metadata_schemalocation" "http://schema.datacove.eu/ElevationGridCoverageMetadata.xsd"
      "wcs_elevation_surfaceType"             "DTM"
      "wcs_elevation_propertyType"            "depth"
      "wcs_coverage_type"                     "ElevationGridCoverage"
      "wcs_enable_request"                    "GetCapabilities GetCoverage"
      "wcs_label"                             "INSPIRE EL WCS Example"
      "ows_srs"                               "EPSG:31466 EPSG:4326"
      "ows_extent"                            "2584000 5480000 2586000 5482000"
      "wcs_resolution"                        "5 5"
      "wcs_bandcount"                         "1"
      "wcs_formats"                           "GEOTIFF_INT16"
    END
  END
```