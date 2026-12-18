{% docs dim_listing_cleansed__minimum_nights %}
Minimum number of nights required to rent this property.

Keep in mind that old listings might have `minimum_nights` set
to 0 in the source tables. Our cleansing algorithm updates this to `1`.

{% enddocs %}


{% docs dim_hosts_cleansed %}
## Cleansed Airbnb hosts

One row per host (`host_id`), cleaned up from the raw hosts data so it's ready for reporting and for joining to listings.

**Lineage:** `airbnb.raw.raw_hosts` → `src_hosts` → **`dim_hosts_cleansed`** → `dim_listings_w_hosts`

### What's changed from the source
| Column | Change |
|---|---|
| `host_name` | `NULL` replaced with `'Anonymous'` |
| all other columns | passed through as they are |

### Columns
- **host_id**: unique ID of the host. Primary key, never null.
- **host_name**: the host's display name, or `'Anonymous'` if the source has none.
- **is_superhost**: `'t'` / `'f'` flag from Airbnb for whether the host has Superhost status.
- **created_at**: when the host record was created.
- **updated_at**: when the host record was last updated in the source.

### Notes
- `'Anonymous'` is a placeholder, not a real name, so filter on it if you need to count hosts with a known name.
- `is_superhost` is stored as text (`'t'`/`'f'`), not a boolean.
{% enddocs %}