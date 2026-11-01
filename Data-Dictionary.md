# Data Dictionary

Part of the [[Data Model|Data-Model]]. Every field of the logical read model and every shared code list, in alphabetical order. A logical model for the API's read side, not a copy of any physical schema; storage names may differ. Types are those of [[Data Model|Data-Model]] section 5.1. Where one field name occurs in several entities with different meanings, each meaning is listed with its entity. The history entity `traffic_event_observation` repeats the fields of `traffic_event` with the same meaning; they are listed once.

This page is assembled from the field tables of the domain pages; when a domain page and this page differ, the domain page applies and this page is corrected (DM-021).

## 1. Entities

| Entity | Page |
|---|---|
| `address` | [[Places|Data-Model-Places]] |
| `admin_region` | [[Places|Data-Model-Places]] |
| `alert_scope` | [[Transit|Data-Model-Transit]] |
| `call_observation` | [[Transit|Data-Model-Transit]] |
| `charge_point` | [[Energy|Data-Model-Energy]] |
| `charge_point_state_observation` | [[Energy|Data-Model-Energy]] |
| `charging_site` | [[Energy|Data-Model-Energy]] |
| `connector` | [[Energy|Data-Model-Energy]] |
| `event_extent` | [[Roads|Data-Model-Roads]] |
| `facility_capacity` | [[Parking|Data-Model-Parking]] |
| `facility_state_observation` | [[Accessibility|Data-Model-Accessibility]] |
| `fuel_price_observation` | [[Energy|Data-Model-Energy]] |
| `fuel_product` | [[Energy|Data-Model-Energy]] |
| `fuel_station` | [[Energy|Data-Model-Energy]] |
| `journey` | [[Transit|Data-Model-Transit]] |
| `junction` | [[Roads|Data-Model-Roads]] |
| `licence` | [[Provenance|Data-Model-Provenance]] |
| `occupancy_observation` | [[Parking|Data-Model-Parking]] |
| `opening_period` | [[Energy|Data-Model-Energy]] |
| `parking_facility` | [[Parking|Data-Model-Parking]] |
| `path_facility` | [[Accessibility|Data-Model-Accessibility]] |
| `place` | [[Places|Data-Model-Places]] |
| `place_alias` | [[Places|Data-Model-Places]] |
| `point_of_interest` | [[Places|Data-Model-Places]] |
| `publisher` | [[Provenance|Data-Model-Provenance]] |
| `punctuality_figure` | [[Transit|Data-Model-Transit]] |
| `road` | [[Roads|Data-Model-Roads]] |
| `road_weather_observation` | [[Weather|Data-Model-Weather]] |
| `road_weather_station` | [[Weather|Data-Model-Weather]] |
| `rule_statement` | [[Data Model|Data-Model]] |
| `rule_topic` | [[Data Model|Data-Model]] |
| `scheduled_call` | [[Transit|Data-Model-Transit]] |
| `service_alert` | [[Transit|Data-Model-Transit]] |
| `sharing_availability_observation` | [[Parking|Data-Model-Parking]] |
| `sharing_station` | [[Parking|Data-Model-Parking]] |
| `source` | [[Provenance|Data-Model-Provenance]] |
| `source_freshness` | [[Provenance|Data-Model-Provenance]] |
| `source_note` | [[Provenance|Data-Model-Provenance]] |
| `station_facility` | [[Accessibility|Data-Model-Accessibility]] |
| `step_free_path` | [[Accessibility|Data-Model-Accessibility]] |
| `stop_place` | [[Transit|Data-Model-Transit]] |
| `stop_point` | [[Transit|Data-Model-Transit]] |
| `text_variant` | [[Provenance|Data-Model-Provenance]] |
| `traffic_event` | [[Roads|Data-Model-Roads]] |
| `traffic_event_observation` | [[Roads|Data-Model-Roads]] |
| `transit_line` | [[Transit|Data-Model-Transit]] |
| `transit_operator` | [[Transit|Data-Model-Transit]] |
| `warning_area` | [[Weather|Data-Model-Weather]] |
| `warning_coverage` | [[Weather|Data-Model-Weather]] |
| `weather_warning` | [[Weather|Data-Model-Weather]] |

## 2. Fields

| Field | Type | Entity | Definition |
|---|---|---|---|
| `acceptance_required` | `bool` | [[parking_facility|Data-Model-Parking]], [[source|Data-Model-Provenance]] | *parking_facility*: True when the occupancy of this facility is served only after the key holder accepted the source's terms (SEC-030)<br>*source*: Whether the key holder must accept terms first |
| `access` | `enum<access>` | [[charging_site|Data-Model-Energy]] | Who may use it |
| `address_id` | `id` | [[address|Data-Model-Places]] | Identity |
| `affected_length_m` | `int` | [[traffic_event|Data-Model-Roads]] | Published length of the affected stretch |
| `air_temp_c` | `decimal(4,1)` | [[road_weather_observation|Data-Model-Weather]] | Air temperature |
| `alert_id` | `id` / `id` → `service_alert` | [[service_alert|Data-Model-Transit]], [[alert_scope|Data-Model-Transit]] | *service_alert*: Identity<br>*alert_scope*: The alert |
| `alert_severity` | `enum<alert_severity>` | [[service_alert|Data-Model-Transit]] | Severity |
| `area_id` | `id` / `id` → `warning_area` | [[warning_area|Data-Model-Weather]], [[warning_coverage|Data-Model-Weather]] | *warning_area*: Identity<br>*warning_coverage*: Covered area |
| `area_kind` | `enum<area_kind>` | [[warning_area|Data-Model-Weather]] | Kind of area |
| `area_name` | `text` | [[warning_area|Data-Model-Weather]] | The issuer's name for the area |
| `attribution_required` | `bool` | [[licence|Data-Model-Provenance]] | Whether attribution is a condition |
| `attribution_text` | `text` | [[source|Data-Model-Provenance]] | The exact notice the licence requires |
| `availability` | `enum<availability>` | [[charge_point_state_observation|Data-Model-Energy]] | State, mapped from the published state and operational status |
| `available_vehicles` | `int` | [[sharing_availability_observation|Data-Model-Parking]] | Vehicles available |
| `body` | `ltext` / `text` | [[rule_statement|Data-Model]], [[source_note|Data-Model-Provenance]], [[text_variant|Data-Model-Provenance]] | *rule_statement*: The rule<br>*source_note*: The note<br>*text_variant*: The text |
| `boundary` | `polygon` | [[admin_region|Data-Model-Places]], [[warning_area|Data-Model-Weather]] | *admin_region*: Outline, where held<br>*warning_area*: Outline |
| `brand` | `text` | [[fuel_station|Data-Model-Energy]] | Brand as published |
| `cable` | `enum<cable>` | [[connector|Data-Model-Energy]] | Whether a cable is attached |
| `call_order` | `int` / → `scheduled_call` | [[scheduled_call|Data-Model-Transit]], [[call_observation|Data-Model-Transit]] | *scheduled_call*: Position in the journey<br>*call_observation*: The call |
| `call_status` | `enum<call_status>` | [[call_observation|Data-Model-Transit]] | Published status of the call |
| `category` | `enum<poi_category>` | [[point_of_interest|Data-Model-Places]] | What it is |
| `cause` | `enum<alert_cause>` | [[service_alert|Data-Model-Transit]] | Cause |
| `chainage_km` | `decimal(6,1)` | [[junction|Data-Model-Roads]] | Position along the road |
| `changed_at` | `instant` | [[record envelope|Data-Model]] | When the content last differed |
| `changes_statement` | `text` | [[source|Data-Model-Provenance]] | The modification statement, where the licence asks for one |
| `closes_at` | `time` | [[opening_period|Data-Model-Energy]] | Interval |
| `connector_type` | `enum<connector_type>` | [[connector|Data-Model-Energy]] | The plug family the API speaks |
| `currency` | `currency` | [[fuel_price_observation|Data-Model-Energy]] | Currency |
| `current_kind` | `enum<current_kind>` | [[charge_point|Data-Model-Energy]] | Current type |
| `data_as_of` | `instant` | [[source_freshness|Data-Model-Provenance]] | Instant of the newest data |
| `delay_min` | `int` | [[traffic_event|Data-Model-Roads]] | Published delay |
| `description` | `ltext` | [[traffic_event|Data-Model-Roads]], [[service_alert|Data-Model-Transit]], [[weather_warning|Data-Model-Weather]] | *traffic_event*: Longer text<br>*service_alert*: Text<br>*weather_warning*: The official text, never edited |
| `destination_label` | `text` | [[journey|Data-Model-Transit]] | Headsign |
| `dew_point_c` | `decimal(4,1)` | [[road_weather_observation|Data-Model-Weather]] | Dew point |
| `direction` | `enum<direction>` | [[traffic_event|Data-Model-Roads]], [[parking_facility|Data-Model-Parking]] | *traffic_event*: Affected carriageway<br>*parking_facility*: Carriageway it is reached from |
| `direction_label` | `text` | [[traffic_event|Data-Model-Roads]] | Signed destination of the carriageway, as published |
| `display_name` | `text` | [[publisher|Data-Model-Provenance]] | The name the licence requires |
| `domain` | `enum<domain>` | [[source|Data-Model-Provenance]] | Owning domain |
| `effect` | `enum<alert_effect>` | [[service_alert|Data-Model-Transit]] | Effect |
| `event_id` | `id` / `id` → `traffic_event` | [[traffic_event|Data-Model-Roads]], [[event_extent|Data-Model-Roads]], [[traffic_event_observation|Data-Model-Roads]] | *traffic_event*: Identity<br>*event_extent*: Owning event<br>*traffic_event_observation*: The event |
| `event_kind` | `enum<event_kind>` | [[traffic_event|Data-Model-Roads]] | What it is |
| `evse_code` | `key` | [[charge_point|Data-Model-Energy]] | Public identifier of the point, where published |
| `expected_arrival_at` | `instant` | [[call_observation|Data-Model-Transit]] | Expected arrival |
| `expected_back_at` | `instant` | [[station_facility|Data-Model-Accessibility]] | When the operator expects it back in service |
| `expected_departure_at` | `instant` | [[call_observation|Data-Model-Transit]] | Expected departure |
| `expected_platform` | `text` | [[call_observation|Data-Model-Transit]] | Changed platform |
| `extent` | `polygon` | [[place|Data-Model-Places]] | Outline or envelope |
| `extra` | `bool` | [[journey|Data-Model-Transit]] | True for a run not in the published timetable |
| `facility_id` | `id` / `id` → `parking_facility` / `id` → `station_facility` | [[parking_facility|Data-Model-Parking]], [[station_facility|Data-Model-Accessibility]], [[facility_capacity|Data-Model-Parking]], [[occupancy_observation|Data-Model-Parking]], [[facility_state_observation|Data-Model-Accessibility]], [[path_facility|Data-Model-Accessibility]] | *parking_facility, station_facility*: Identity<br>*facility_capacity, occupancy_observation*: The facility<br>*facility_state_observation*: The facility<br>*path_facility*: Needed facility |
| `facility_kind` | `enum<facility_kind>` | [[station_facility|Data-Model-Accessibility]] | What it is |
| `facility_status` | `enum<facility_status>` | [[station_facility|Data-Model-Accessibility]], [[facility_state_observation|Data-Model-Accessibility]] | *station_facility*: Current state<br>*facility_state_observation*: New state |
| `field` | `text` | [[text_variant|Data-Model-Provenance]] | Which field it translates |
| `free_spaces` | `int` | [[occupancy_observation|Data-Model-Parking]] | Free spaces, where published |
| `freshness_target_s` | `int` | [[source|Data-Model-Provenance]] | Design target for the age of the newest data |
| `freshness_version` | `text` | [[source_freshness|Data-Model-Provenance]] | Version for entity tags |
| `from_junction_id` | `id` → `junction` | [[traffic_event|Data-Model-Roads]] | Junctions that bound the stretch |
| `from_km` | `decimal(6,1)` | [[traffic_event|Data-Model-Roads]], [[event_extent|Data-Model-Roads]] | *traffic_event*: Chainage of the primary stretch<br>*event_extent*: Chainage |
| `from_label` | `ltext` | [[step_free_path|Data-Model-Accessibility]] | Start and end of the path |
| `geometry` | `line` | [[road|Data-Model-Roads]] | Centre line, both directions |
| `hazard` | `enum<hazard>` | [[weather_warning|Data-Model-Weather]] | What the warning is about, mapped from the issuer's event code |
| `headline` | `ltext` | [[traffic_event|Data-Model-Roads]], [[service_alert|Data-Model-Transit]], [[weather_warning|Data-Model-Weather]] | *traffic_event*: Short title<br>*service_alert*: Title<br>*weather_warning*: Headline |
| `house_number` | `text` | [[address|Data-Model-Places]], [[point_of_interest|Data-Model-Places]], [[fuel_station|Data-Model-Energy]], [[charging_site|Data-Model-Energy]] | *address*: House number as published, with suffix<br>*point_of_interest*: Address where published<br>*fuel_station, charging_site*: Address |
| `instruction` | `ltext` | [[weather_warning|Data-Model-Weather]] | The official advice |
| `issuer_name` | `text` | [[weather_warning|Data-Model-Weather]] | The issuing authority |
| `journey_id` | `id` / `id` → `journey` / → `scheduled_call` | [[journey|Data-Model-Transit]], [[scheduled_call|Data-Model-Transit]], [[call_observation|Data-Model-Transit]] | *journey*: Identity<br>*scheduled_call*: The journey<br>*call_observation*: The call |
| `junction_id` | `id` | [[junction|Data-Model-Roads]] | Identity |
| `junction_kind` | `enum<junction_kind>` | [[junction|Data-Model-Roads]] | What it is |
| `label` | `text` / `ltext` | [[place_alias|Data-Model-Places]], [[fuel_product|Data-Model-Energy]] | *place_alias*: The name as written<br>*fuel_product*: Display name |
| `lanes_closed` | `int` | [[traffic_event|Data-Model-Roads]] | Lanes closed, where published |
| `lanes_total` | `int` | [[traffic_event|Data-Model-Roads]] | Lanes in that direction, where published |
| `lang` | `text` | [[place_alias|Data-Model-Places]], [[source_note|Data-Model-Provenance]], [[text_variant|Data-Model-Provenance]] | *place_alias*: Language of the name<br>*source_note*: Language of the note, never translated in place (LIC-003)<br>*text_variant*: Language |
| `legal_basis` | `text` | [[rule_statement|Data-Model]] | The legal reference |
| `length_km` | `decimal(6,1)` | [[road|Data-Model-Roads]] | Signed length |
| `level_label` | `ltext` | [[weather_warning|Data-Model-Weather]] | The issuer's name for the level |
| `licence_code` | `key` / `key` → `licence` | [[licence|Data-Model-Provenance]], [[source|Data-Model-Provenance]] | *licence*: Identity<br>*source*: Licence |
| `licence_name` | `text` | [[licence|Data-Model-Provenance]] | Full name |
| `licence_url` | `text` | [[licence|Data-Model-Provenance]] | Canonical text |
| `line_id` | `id` / `id` → `transit_line` | [[transit_line|Data-Model-Transit]], [[journey|Data-Model-Transit]], [[alert_scope|Data-Model-Transit]] | *transit_line*: Identity<br>*journey*: Line<br>*alert_scope*: Affected line |
| `line_name` | `text` | [[transit_line|Data-Model-Transit]] | Public name |
| `locality` | `text` | [[address|Data-Model-Places]], [[point_of_interest|Data-Model-Places]], [[fuel_station|Data-Model-Energy]], [[charging_site|Data-Model-Energy]] | *address*: Town or locality name<br>*point_of_interest*: Address where published<br>*fuel_station, charging_site*: Address |
| `location` | `point` | [[place|Data-Model-Places]], [[address|Data-Model-Places]], [[point_of_interest|Data-Model-Places]], [[junction|Data-Model-Roads]], [[fuel_station|Data-Model-Energy]], [[charging_site|Data-Model-Energy]], [[sharing_station|Data-Model-Parking]], [[stop_point|Data-Model-Transit]], [[road_weather_station|Data-Model-Weather]], [[traffic_event|Data-Model-Roads]], [[stop_place|Data-Model-Transit]], [[charge_point|Data-Model-Energy]], [[parking_facility|Data-Model-Parking]], [[station_facility|Data-Model-Accessibility]] | *place*: The one representative point every operation uses (FR-PLACE-003)<br>*address*: Position of the entrance or building<br>*point_of_interest, junction, fuel_station, charging_site, sharing_station, stop_point, road_weather_station*: Position<br>*traffic_event, stop_place*: Representative point<br>*charge_point*: Position when it differs from the site<br>*parking_facility*: Position of the entrance or centre<br>*station_facility*: Position, where published |
| `message_status` | `enum<message_status>` | [[weather_warning|Data-Model-Weather]] | Lifecycle of the message |
| `modes` | `list<enum<transport_mode>>` | [[stop_place|Data-Model-Transit]] | Modes served, derived from the lines calling |
| `name` | `ltext` / `text` | [[admin_region|Data-Model-Places]], [[place|Data-Model-Places]], [[point_of_interest|Data-Model-Places]], [[fuel_station|Data-Model-Energy]], [[charging_site|Data-Model-Energy]], [[parking_facility|Data-Model-Parking]], [[sharing_station|Data-Model-Parking]], [[stop_place|Data-Model-Transit]], [[transit_operator|Data-Model-Transit]], [[road_weather_station|Data-Model-Weather]], [[road|Data-Model-Roads]], [[junction|Data-Model-Roads]] | *admin_region*: Official name<br>*place*: Display name as published<br>*point_of_interest, fuel_station, charging_site, parking_facility, sharing_station, stop_place, transit_operator, road_weather_station*: Name as published<br>*road*: A descriptive name, for example the end points<br>*junction*: Junction name as signed |
| `name_kind` | `enum<name_kind>` | [[place_alias|Data-Model-Places]] | Why this name exists |
| `national_stop_code` | `key` | [[stop_place|Data-Model-Transit]] | The national identifier, where published |
| `note_kind` | `enum<note_kind>` | [[source_note|Data-Model-Provenance]] | Kind of note |
| `number` | `text` | [[junction|Data-Model-Roads]] | Junction number |
| `number_fold` | `text` | [[address|Data-Model-Places]] | Search keys: street folded; house number lower-cased without spaces (FR-PLACE-006) |
| `observed_at` | `instant` | [[traffic_event_observation|Data-Model-Roads]], [[fuel_price_observation|Data-Model-Energy]], [[charge_point_state_observation|Data-Model-Energy]], [[occupancy_observation|Data-Model-Parking]], [[sharing_availability_observation|Data-Model-Parking]], [[call_observation|Data-Model-Transit]], [[facility_state_observation|Data-Model-Accessibility]], [[road_weather_observation|Data-Model-Weather]] | *traffic_event_observation*: When this version was current<br>*fuel_price_observation*: When the price was valid per the source<br>*charge_point_state_observation*: When the state was true per the source<br>*occupancy_observation*: When the reading was true per the source<br>*sharing_availability_observation*: When the count was true<br>*call_observation*: When the update was published or observed<br>*facility_state_observation*: When the change was seen<br>*road_weather_observation*: Measurement instant |
| `occupancy_status` | `enum<occupancy_status>` | [[occupancy_observation|Data-Model-Parking]] | Published or mapped status |
| `official_key` | `key` | [[place|Data-Model-Places]] | The statistical key of a municipality or district |
| `on_time_share_pct` | `decimal(5,2)` | [[punctuality_figure|Data-Model-Transit]] | Share on time, as published |
| `open_state` | `enum<open_state>` | [[fuel_station|Data-Model-Energy]] | Whether the station is open, as last published |
| `open_state_at` | `instant` | [[fuel_station|Data-Model-Energy]] | When `open_state` was observed |
| `opening_hours_text` | `text` | [[point_of_interest|Data-Model-Places]] | Opening hours as published |
| `opens_at` | `time` | [[opening_period|Data-Model-Energy]] | Interval |
| `operator_id` | `id` / `id` → `transit_operator` | [[transit_operator|Data-Model-Transit]], [[transit_line|Data-Model-Transit]] | *transit_operator*: Identity<br>*transit_line*: Operator |
| `operator_name` | `text` | [[charging_site|Data-Model-Energy]], [[parking_facility|Data-Model-Parking]], [[sharing_station|Data-Model-Parking]], [[station_facility|Data-Model-Accessibility]] | *charging_site, parking_facility*: Operator as published<br>*sharing_station*: Scheme operator<br>*station_facility*: Operator of the facility |
| `origin_key` | `key` | [[record envelope|Data-Model]] | The publisher's own key for the record, unique within `source_ref` |
| `outline` | `polygon` | [[parking_facility|Data-Model-Parking]] | Area, where published |
| `owner_entity` | `text` | [[text_variant|Data-Model-Provenance]] | Entity of the owning record |
| `owner_id` | `id` | [[text_variant|Data-Model-Provenance]] | Owning record |
| `parent_code` | `key` → `admin_region` | [[admin_region|Data-Model-Places]] | The enclosing region |
| `parent_id` | `id` → `stop_place` | [[stop_place|Data-Model-Transit]] | Enclosing stop place |
| `parking_kind` | `enum<parking_kind>` | [[parking_facility|Data-Model-Parking]] | What it is |
| `path_id` | `id` / `id` → `step_free_path` | [[step_free_path|Data-Model-Accessibility]], [[path_facility|Data-Model-Accessibility]] | *step_free_path*: Identity<br>*path_facility*: Path |
| `period_from` | `instant` | [[punctuality_figure|Data-Model-Transit]] | Period |
| `period_to` | `instant` | [[punctuality_figure|Data-Model-Transit]] | Period |
| `place_id` | `id` / `id` → `place` | [[place|Data-Model-Places]], [[place_alias|Data-Model-Places]] | *place*: Identity<br>*place_alias*: Named place |
| `place_kind` | `enum<place_kind>` | [[place|Data-Model-Places]] | What kind of place |
| `planned_arrival_at` | `instant` | [[scheduled_call|Data-Model-Transit]] | Planned arrival |
| `planned_departure_at` | `instant` | [[scheduled_call|Data-Model-Transit]] | Planned departure |
| `planned_platform` | `text` | [[scheduled_call|Data-Model-Transit]] | Planned platform |
| `platform_label` | `text` | [[stop_point|Data-Model-Transit]] | Platform or track |
| `plug_standard` | `enum<plug_standard>` | [[connector|Data-Model-Energy]] | The formal standard as published, from which `connector_type` is mapped |
| `poi_id` | `id` | [[point_of_interest|Data-Model-Places]] | Identity |
| `point_id` | `id` / `id` → `charge_point` | [[charge_point|Data-Model-Energy]], [[connector|Data-Model-Energy]], [[charge_point_state_observation|Data-Model-Energy]] | *charge_point*: Identity<br>*connector*: Owning point<br>*charge_point_state_observation*: The point |
| `position` | `int` | [[rule_statement|Data-Model]], [[event_extent|Data-Model-Roads]], [[connector|Data-Model-Energy]], [[path_facility|Data-Model-Accessibility]] | *rule_statement*: Order within the topic<br>*event_extent*: Order of the stretch<br>*connector*: Order<br>*path_facility*: Order along the path |
| `position_text` | `ltext` | [[station_facility|Data-Model-Accessibility]] | Where it is, in the operator's words ("platform 4/5 to the main hall") |
| `postcode` | `text` | [[address|Data-Model-Places]], [[point_of_interest|Data-Model-Places]], [[fuel_station|Data-Model-Energy]], [[charging_site|Data-Model-Energy]] | *address*: Postcode<br>*point_of_interest*: Address where published<br>*fuel_station, charging_site*: Address |
| `power_max_kw` | `decimal(7,2)` | [[charge_point|Data-Model-Energy]], [[connector|Data-Model-Energy]] | *charge_point*: Highest power of any connector<br>*connector*: Highest power of this connector |
| `price` | `decimal(6,3)` | [[fuel_price_observation|Data-Model-Energy]] | Price as published |
| `price_unit` | `enum<price_unit>` | [[fuel_product|Data-Model-Energy]] | Unit the price is per (kilogram for `h2`, `cng`, `lng`) |
| `primary_event_id` | `id` → `traffic_event` | [[traffic_event|Data-Model-Roads]] | Set when this record describes the same real-world situation as another source's record; the primary is served, the duplicates add their attribution (FR-ROAD-007) |
| `prior_status` | `enum<facility_status>` | [[facility_state_observation|Data-Model-Accessibility]] | State before |
| `product_code` | `enum<fuel_type>` / `enum<fuel_type>` → `fuel_product` | [[fuel_product|Data-Model-Energy]], [[fuel_price_observation|Data-Model-Energy]] | *fuel_product*: Product<br>*fuel_price_observation*: The product |
| `prominence` | `int` | [[place|Data-Model-Places]] | Search weight that breaks ties between equal names |
| `public_holiday` | `bool` | [[opening_period|Data-Model-Energy]] | True when the row applies on public holidays instead of the weekday |
| `published_at` | `instant` | [[record envelope|Data-Model]], [[weather_warning|Data-Model-Weather]] | *(record envelope)*: The publisher's timestamp for this version<br>*weather_warning*: When the issuer sent this version |
| `publisher_id` | `id` / `id` → `publisher` | [[publisher|Data-Model-Provenance]], [[source|Data-Model-Provenance]] | *publisher*: Identity<br>*source*: Publisher |
| `recorded_at` | `instant` | [[record envelope|Data-Model]] | When this version became valid in the read side |
| `region_code` | `key` / `key` → `admin_region` | [[admin_region|Data-Model-Places]], [[place|Data-Model-Places]], [[address|Data-Model-Places]], [[point_of_interest|Data-Model-Places]], [[fuel_station|Data-Model-Energy]], [[stop_place|Data-Model-Transit]], [[alert_scope|Data-Model-Transit]], [[punctuality_figure|Data-Model-Transit]], [[warning_area|Data-Model-Weather]] | *admin_region*: Identity of the region<br>*place*: Smallest enclosing region<br>*address, point_of_interest, fuel_station, stop_place*: Enclosing region<br>*alert_scope*: Affected region<br>*punctuality_figure*: Region<br>*warning_area*: The administrative region it matches, where one does |
| `region_level` | `enum<region_level>` | [[admin_region|Data-Model-Places]] | Level in the tree |
| `register_version` | `date` | [[source|Data-Model-Provenance]] | Version of the register entry |
| `review_signed_on` | `date` | [[source|Data-Model-Provenance]] | When the licence review was signed off |
| `reviewed_on` | `date` | [[rule_topic|Data-Model]] | When the text was last reviewed |
| `road_class` | `enum<road_class>` | [[road|Data-Model-Roads]], [[traffic_event|Data-Model-Roads]] | *road*: Class of the road<br>*traffic_event*: Class of the affected road |
| `road_ref` | `key` / `key` → `road` | [[road|Data-Model-Roads]], [[junction|Data-Model-Roads]], [[traffic_event|Data-Model-Roads]], [[event_extent|Data-Model-Roads]], [[parking_facility|Data-Model-Parking]], [[road_weather_station|Data-Model-Weather]] | *road*: Identity and designation<br>*junction*: The road it lies on<br>*traffic_event*: Affected road<br>*event_extent*: Road of this stretch<br>*parking_facility*: The motorway it serves, for rest areas and lorry parking<br>*road_weather_station*: Road it watches |
| `scope_kind` | `enum<scope_kind>` | [[alert_scope|Data-Model-Transit]] | What the row names |
| `search_fold` | `text` | [[place_alias|Data-Model-Places]], [[stop_place|Data-Model-Transit]] | *place_alias*: The search key (FR-PLACE-001)<br>*stop_place*: Name search key |
| `service_date` | `date` | [[journey|Data-Model-Transit]] | Operating day; calls may fall after midnight of it |
| `severity` | `enum<severity>` | [[traffic_event|Data-Model-Roads]] | Effect on traffic, by a documented mapping from the published facts |
| `shape` | `geometry` | [[traffic_event|Data-Model-Roads]], [[event_extent|Data-Model-Roads]] | *traffic_event*: Line or point geometry of the primary stretch<br>*event_extent*: Geometry |
| `share_alike` | `bool` | [[licence|Data-Model-Provenance]] | Share-alike obligation |
| `share_alike_offer_url` | `text` | [[source|Data-Model-Provenance]] | Where the derived database is offered |
| `site_id` | `id` / `id` → `charging_site` | [[charging_site|Data-Model-Energy]], [[charge_point|Data-Model-Energy]] | *charging_site*: Identity<br>*charge_point*: Owning site |
| `source_ref` | `key` → `source` / `key` | [[record envelope|Data-Model]], [[fuel_price_observation|Data-Model-Energy]], [[charge_point_state_observation|Data-Model-Energy]], [[occupancy_observation|Data-Model-Parking]], [[call_observation|Data-Model-Transit]], [[punctuality_figure|Data-Model-Transit]], [[source|Data-Model-Provenance]], [[source_note|Data-Model-Provenance]], [[source_freshness|Data-Model-Provenance]], [[text_variant|Data-Model-Provenance]] | *(record envelope)*: The source family the record comes from<br>*fuel_price_observation*: Source of the price; may differ from the station's<br>*charge_point_state_observation*: Source of the state; may differ from the site's<br>*occupancy_observation*: Source of the reading; may differ from the facility's<br>*call_observation*: Source of the update<br>*punctuality_figure*: Publisher's source<br>*source*: Identity<br>*source_note, source_freshness*: Source<br>*text_variant*: Source of the original |
| `stale_after_s` | `int` | [[source|Data-Model-Provenance]] | Age beyond which the data is stale |
| `statement_id` | `id` | [[rule_statement|Data-Model]] | Identity |
| `states` | `list<key>` | [[road|Data-Model-Roads]] | States the road crosses |
| `station_id` | `id` / `id` → `fuel_station` / `id` → `sharing_station` / `id` → `road_weather_station` | [[fuel_station|Data-Model-Energy]], [[sharing_station|Data-Model-Parking]], [[road_weather_station|Data-Model-Weather]], [[opening_period|Data-Model-Energy]], [[fuel_price_observation|Data-Model-Energy]], [[sharing_availability_observation|Data-Model-Parking]], [[road_weather_observation|Data-Model-Weather]] | *fuel_station, sharing_station, road_weather_station*: Identity<br>*opening_period, fuel_price_observation*: The station<br>*sharing_availability_observation*: The station<br>*road_weather_observation*: Station |
| `status_changed_at` | `instant` | [[station_facility|Data-Model-Accessibility]] | Since when the current state holds |
| `status_note` | `ltext` | [[station_facility|Data-Model-Accessibility]], [[facility_state_observation|Data-Model-Accessibility]] | *station_facility*: The operator's explanation of the state<br>*facility_state_observation*: Explanation at the time |
| `status_observed_at` | `instant` | [[station_facility|Data-Model-Accessibility]] | When the current state was last confirmed |
| `stop_place_id` | `id` / `id` → `stop_place` | [[stop_place|Data-Model-Transit]], [[stop_point|Data-Model-Transit]], [[alert_scope|Data-Model-Transit]], [[station_facility|Data-Model-Accessibility]], [[step_free_path|Data-Model-Accessibility]] | *stop_place*: Identity<br>*stop_point*: Owning stop place<br>*alert_scope*: Affected stop place<br>*station_facility*: Station it belongs to<br>*step_free_path*: Station |
| `stop_point_id` | `id` / `id` → `stop_point` | [[stop_point|Data-Model-Transit]], [[scheduled_call|Data-Model-Transit]] | *stop_point*: Identity<br>*scheduled_call*: Where it calls |
| `street` | `text` | [[address|Data-Model-Places]], [[point_of_interest|Data-Model-Places]], [[fuel_station|Data-Model-Energy]], [[charging_site|Data-Model-Energy]] | *address*: Street name as published<br>*point_of_interest*: Address where published<br>*fuel_station, charging_site*: Address |
| `street_fold` | `text` | [[address|Data-Model-Places]] | Search keys: street folded; house number lower-cased without spaces (FR-PLACE-006) |
| `successor_id` | `id` → `place` | [[place|Data-Model-Places]] | The place that replaced a retired one |
| `surface_state` | `enum<surface_state>` | [[road_weather_observation|Data-Model-Weather]] | Road surface |
| `surface_temp_c` | `decimal(4,1)` | [[road_weather_observation|Data-Model-Weather]] | Surface temperature |
| `terms_url` | `text` | [[source|Data-Model-Provenance]] | Terms to follow or accept |
| `text_lang` | `text` | [[traffic_event|Data-Model-Roads]], [[service_alert|Data-Model-Transit]], [[weather_warning|Data-Model-Weather]] | *traffic_event*: Language of the original text<br>*service_alert*: Original language<br>*weather_warning*: Language of the original wording |
| `text_origin` | `enum<text_origin>` | [[text_variant|Data-Model-Provenance]] | How the text came to be |
| `title` | `ltext` | [[rule_topic|Data-Model]] | Title of the topic |
| `to_junction_id` | `id` → `junction` | [[traffic_event|Data-Model-Roads]] | Junctions that bound the stretch |
| `to_km` | `decimal(6,1)` | [[traffic_event|Data-Model-Roads]], [[event_extent|Data-Model-Roads]] | *traffic_event*: Chainage of the primary stretch<br>*event_extent*: Chainage |
| `to_label` | `ltext` | [[step_free_path|Data-Model-Accessibility]] | Start and end of the path |
| `topic_code` | `enum<rule_topic>` | [[rule_statement|Data-Model]] | Owning topic |
| `total_spaces` | `int` | [[facility_capacity|Data-Model-Parking]], [[occupancy_observation|Data-Model-Parking]] | *facility_capacity*: Number of spaces<br>*occupancy_observation*: Spaces counted in this reading, which may differ from the static capacity |
| `transport_mode` | `enum<transport_mode>` | [[transit_line|Data-Model-Transit]], [[alert_scope|Data-Model-Transit]] | *transit_line*: Mode<br>*alert_scope*: Affected mode |
| `use_classes` | `list<enum<use_class>>` | [[source|Data-Model-Provenance]] | Use classes the licence permits |
| `valid_from` | `instant` | [[traffic_event|Data-Model-Roads]], [[service_alert|Data-Model-Transit]], [[weather_warning|Data-Model-Weather]] | *traffic_event*: Start of validity, planned or observed<br>*service_alert*: Start of validity<br>*weather_warning*: Onset |
| `valid_to` | `instant` | [[traffic_event|Data-Model-Roads]], [[service_alert|Data-Model-Transit]], [[weather_warning|Data-Model-Weather]] | *traffic_event, service_alert*: End of validity<br>*weather_warning*: Expiry |
| `vehicle_class` | `enum<vehicle_class>` | [[facility_capacity|Data-Model-Parking]], [[sharing_station|Data-Model-Parking]] | *facility_capacity*: Who the spaces are for<br>*sharing_station*: Vehicles offered |
| `vehicle_classes` | `list<enum<vehicle_class>>` | [[rule_statement|Data-Model]] | Vehicles the rule applies to |
| `version_no` | `int` | [[traffic_event_observation|Data-Model-Roads]] | Version counter |
| `warning_id` | `id` / `id` → `weather_warning` | [[weather_warning|Data-Model-Weather]], [[warning_coverage|Data-Model-Weather]] | *weather_warning*: Identity<br>*warning_coverage*: Warning |
| `warning_level` | `int` | [[weather_warning|Data-Model-Weather]] | The issuer's level, unchanged (FR-WEATHER-002) |
| `website` | `text` | [[publisher|Data-Model-Provenance]] | Publisher's site |
| `weekday` | `int` | [[opening_period|Data-Model-Energy]] | Day |
| `withdrawn_at` | `instant` | [[record envelope|Data-Model]] | When the publisher stopped publishing the record (soft close) |

## 3. Shared code lists

Every list is **closed in storage** and **open in the API** (DM-013, ENV-050): a client must tolerate a value it does not know. Unless stated, the stored code and the API value are the same string.

### `access`

| Value | Meaning |
|---|---|
| `public` | Anyone may use it |
| `restricted` | Customers, residents, members or another limited group only |
| `unknown` | Not published |

### `alert_cause`

`accident`, `construction`, `weather`, `technical_problem`, `strike`, `police_activity`, `medical_emergency`, `demonstration`, `holiday`, `maintenance`, `other`. The reason a service alert gives; null when none is published.

### `alert_effect`

| Value | Meaning |
|---|---|
| `no_service` | The affected lines or stops are not served |
| `reduced_service` | Fewer journeys than planned |
| `significant_delays` | Journeys run with large delays |
| `detour` | Journeys run on another route |
| `stop_moved` | A stop is served at another position |
| `other` | Any other effect |

### `alert_severity`

Ordered `info` < `minor` < `major` < `severe`. The severity of a service alert as published or mapped.

### `area_kind`

`county`, `municipality`, `coast`, `lake`, `sea`, `other`: the kind of area a weather warning is issued for.

### `availability`

| Value | Meaning |
|---|---|
| `available` | Free to start charging |
| `occupied` | A vehicle is charging or connected |
| `reserved` | Reserved for a user |
| `out_of_order` | Not working, or not in operation |
| `unknown` | No fresh state |

### `cable`

`attached` (the connector has its own cable), `socket` (bring a cable), `unknown`.

### `call_status`

| Value | Meaning |
|---|---|
| `scheduled` | Runs as planned as far as known |
| `cancelled` | The call does not take place; it stays in the list (FR-TRANSIT-004) |
| `extra` | An additional call not in the timetable |
| `unknown` | No status |

The API's `status` adds `on_time` and `delayed`, derived from `delayMin` by a documented threshold.

### `connector_type`

The plug family the API speaks, mapped from `plug_standard`.

| Value | Meaning |
|---|---|
| `type2` | IEC 62196-2 Type 2 (AC) |
| `ccs2` | Combined Charging System, Combo 2 (DC) |
| `chademo` | CHAdeMO (DC) |
| `type1` | SAE J1772 / IEC 62196-2 Type 1 (AC) |
| `ccs1` | Combined Charging System, Combo 1 (DC) |
| `schuko` | Domestic socket CEE 7/4 |
| `nacs` | North American Charging Standard (SAE J3400) |
| `other` | Any other plug |

### `current_kind`

`ac` (alternating current), `dc` (direct current).

### `direction`

`north`, `east`, `south`, `west`, `both`, `unknown`: the carriageway of a road, by the general compass direction of travel on it. `both` affects both carriageways.

### `domain`

`places`, `roads`, `energy`, `parking`, `transit`, `accessibility`, `weather`, `rules`: the domain a source belongs to.

### `event_kind`

| Value | Meaning |
|---|---|
| `closure` | The road or a part of it is closed |
| `roadworks` | Works on or beside the road |
| `jam` | Slow or stationary traffic |
| `accident` | A collision or a broken-down vehicle |
| `hazard` | An object, animal, person or condition on the road |
| `restriction` | A restriction such as a weight, height or vehicle-class limit |
| `weather` | Traffic affected by weather |
| `other` | Anything else, including unmapped codes (ENV-051) |

### `facility_kind`

`elevator`, `escalator`, `ramp`, `other`: a station facility.

### `facility_status`

| Value | Meaning |
|---|---|
| `operative` | In service |
| `inoperative` | Out of service |
| `unknown` | Not known, or not confirmed within the stale threshold |

### `fuel_type`

| Value | Meaning | Unit |
|---|---|---|
| `e5` | Petrol, up to 5 % ethanol (Super E5) | litre |
| `e10` | Petrol, up to 10 % ethanol (Super E10) | litre |
| `diesel` | Diesel | litre |
| `lpg` | Liquefied petroleum gas | litre |
| `cng` | Compressed natural gas | kilogram |
| `lng` | Liquefied natural gas | kilogram |
| `h2` | Hydrogen | kilogram |

### `hazard`

`thunderstorm`, `wind`, `rain`, `snow`, `ice`, `fog`, `heat`, `frost`, `uv`, `flood`, `other`: the subject of an official weather warning, mapped from the issuer's event code.

### `junction_kind`

`exit`, `interchange`, `triangle`, `service_area`, `other`.

### `licence_category`

`attribution`, `zero`, `share_alike`, `restricted_purpose`, `acceptance`, `official`: the categories of [[Data Licensing and Attribution|Spec-Data-Licensing-and-Attribution]] section 1.

### `message_status`

`issued` (a new warning), `updated` (a new version of a warning), `cancelled` (withdrawn by the issuer before its end).

### `name_kind`

`official`, `alternate`, `exonym` (a name in another language, such as "Cologne"), `postcode`. The API's `matchedOn` reports `name` for `official`, `alternate_name` for `alternate` and `exonym`, `postcode` for `postcode`.

### `note_kind`

`condition` (a legal condition of use), `purpose` (the purpose the data may serve).

### `occupancy_status`

| Value | Meaning |
|---|---|
| `free` | Spaces available |
| `filling` | Few spaces left |
| `full` | No space |
| `closed` | The facility is closed |
| `unknown` | No status published |

### `open_state`

`open`, `closed`, `unknown`: whether a station is open, never a nullable boolean (CONV-012).

### `parking_kind`

`garage`, `lot`, `park_and_ride`, `rest_area`, `truck_parking`, `on_street`, `other`.

### `place_kind`

`municipality`, `district`, `locality`, `region`, `state`, `station_area`, `other`.

### `plug_standard`

The formal standard as published: `iec_62196_t1`, `iec_62196_t2`, `iec_62196_t2_combo`, `iec_62196_t1_combo`, `chademo`, `sae_j3400`, `domestic_f`, `iec_60309_industrial`, `other`. Each maps to one `connector_type`.

### `poi_category`

`hospital`, `pharmacy`, `police`, `fire_station`, `rest_area`, `workshop`, `supermarket`, `toilet`, `atm`, `other`.

### `price_unit`

`litre`, `kilogram`.

### `region_level`

`state`, `district`, `municipality`.

### `road_class`

`motorway`, `federal`, `state`, `urban`, `other`. The same values as the public `road_class` filter.

### `rule_topic`

`lorry_sunday_ban`, `holiday_ban`, `speed_limits`, `winter_tyres`, `emission_zones`, `emergency_corridor`, and further curated topics.

### `scope_kind`

`line`, `stop_place`, `mode`, `region`: what one row of an alert's scope names.

### `severity`

Ordered `info` < `minor` < `lane_closed` < `major` < `road_closed`: the effect of a traffic event on traffic.

| Value | Meaning |
|---|---|
| `info` | No effect on capacity |
| `minor` | Small effect, for example a hard-shoulder closure |
| `lane_closed` | At least one lane closed |
| `major` | Large effect, long delays expected |
| `road_closed` | The carriageway is closed |

### `surface_state`

`dry`, `damp`, `wet`, `ice`, `snow`, `frost`, `unknown`.

### `text_origin`

`original` (as published), `curated` (translated or written by a person), `machine` (machine-translated).

### `transport_mode`

| Value | Meaning |
|---|---|
| `long_distance_rail` | Long-distance trains |
| `regional_rail` | Regional trains |
| `suburban_rail` | Suburban rail (S-Bahn) |
| `subway` | Underground (U-Bahn) |
| `tram` | Tram and light rail |
| `bus` | Bus and coach |
| `ferry` | Ferry |
| `other` | Any other mode, for example on-demand services |

### `use_class`

`consumer`, `non_commercial`, `commercial`: the kind of use a plan represents, matched against each source's permitted use classes.

### `vehicle_class`

`car`, `lorry`, `coach`, `motorhome`, `motorcycle`, `disabled` (spaces for disabled drivers), `all` (the facility total).

### Warning level

Not a code list but a closed integer scale, kept exactly as issued (FR-WEATHER-002):

| Level | Meaning |
|---|---|
| 0 | Advance information |
| 1 | Weather warning (minor) |
| 2 | Markedly severe weather |
| 3 | Severe weather |
| 4 | Extreme weather |

## 4. Model vocabulary

| Term | Definition |
|---|---|
| Current-state record | A record holding only the newest known state of a thing, replaced by each newer state |
| Event record | A situation with a validity interval, kept in its current version and as a series of observations |
| Logical read model | The entities and fields on these pages: the substance of the read contract, independent of storage names |
| Natural key | The publisher's own key of a record (`origin_key`), unique only within its source |
| Observation | One state at one `observed_at`, append-only |
| Record envelope | The fields every record carries: `source_ref`, `origin_key`, `published_at`, `recorded_at`, `changed_at`, `withdrawn_at` |
| Reference record | A record describing a thing that exists, updated in place and soft-closed when withdrawn |
| Representative point | The one point of a located entity used for distances and nearest-neighbour questions |
| Retention class | `REF`, `CUR`, `OBS` or `TRN`; see [[Data Model|Data-Model]] section 5.12 |
| Soft close | Marking a withdrawn record with `withdrawn_at` and keeping it |
| Surrogate id | The stable identity of a record, from which the public id is encoded |
