# Boulder's hourly forecast, collected on an hourly schedule

This repository saves the National Weather Service's hourly forecast for Boulder, Colorado, on a schedule, for INFO 4617/5617's week 14 lab ([chapter 14 of *Web Data Science*](https://cuinfoscience.github.io/Web-Data-Science-Book/ch-14-automation.html)). The schedule says every hour. GitHub doesn't promise to keep it: in fall 2026 it ran the course's copy a few times a day.

- `collector.py` asks the NWS for the forecast (`https://api.weather.gov/gridpoints/BOU/54,75/forecast/hourly`) and adds one row per forecast hour to `forecasts.csv`: about 156 rows a run, covering the next six and a half days.
- `.github/workflows/collect.yml` schedules `collector.py` on GitHub's computers for minute 17 of every hour (UTC), and commits the new rows of each run GitHub starts. Its **Run workflow** button, on the **Actions** tab, runs it at once.
- `forecasts.csv` doesn't exist until the first run makes it.

| Column | Meaning |
|---|---|
| `collected_at` | When the run asked for the forecast (UTC) |
| `update_time` | When the NWS last updated the forecast (`updateTime`; UTC) |
| `start_time` | The hour the row forecasts (Mountain time, with its offset) |
| `temperature` | Degrees Fahrenheit, the unit the API sends by default today (see "If the NWS changes its format") |
| `precip_chance` | Probability of precipitation, percent |
| `wind_speed`, `wind_direction` | As the NWS prints them, such as `5 mph` and `W`; `wind_direction` is empty when the wind is calm (`0 mph`) |
| `short_forecast` | Such as `Clear` or `Chance Snow Showers` |

## Set it up: two settings

`collector.py` does nothing until you set two things at its top. Open it on GitHub, click the pencil (**Edit this file**), change both, and click **Commit changes**.

- `REPOSITORY`: put your GitHub user name in place of `YOUR-USER-NAME`. It goes in the User-Agent that every request carries. The NWS's [documentation](https://www.weather.gov/documentation/services-web-api) says: "A User Agent is required to identify your application. This string can be anything, and the more unique to your application the less likely it will be affected by a security event. If you include contact information (website or email), we can contact you if your string is associated to a security event." This repository is the website: it is already public, and anyone who needs you can open an issue here. You don't have to publish an email address.
- `LAST_DAY`: the last day you want it to collect, as `"YYYY-MM-DD"`, such as the last day of the term.

Until both are set, a run stops with a red X, and the step **Collect the forecast** says `Set REPOSITORY and LAST_DAY at the top of collector.py`.

## Stop it

`collector.py` stops asking the NWS after `LAST_DAY`. After that, each run still starts, prints `Collection ended`, saves nothing, and ends with a green check. To stop the scheduled runs altogether, then or sooner, open the **Actions** tab, click **Collect Boulder's hourly forecast** on the left, open the **⋯** menu at the top right, and choose **Disable workflow** ([GitHub's steps](https://docs.github.com/en/actions/how-tos/manage-workflow-runs/disable-and-enable-workflows)). GitHub also pauses scheduled workflows in a public repository that has had no activity for 60 days.

## If the NWS changes its format

The NWS's API description marks `temperature` as a whole number and `windSpeed` as text, such as `5 mph`, as deprecated: a future version will send each as a small dictionary with its unit (Celsius and kilometers an hour, when the course tried it in December 2026). `collector.py` checks for that. If it happens, the run stops with a red X and `The NWS changed the forecast's format`, and saves nothing, so `forecasts.csv` never mixes the two. Then update `collector.py`, and start a new file.

## The data

The forecasts come from the [National Weather Service API](https://www.weather.gov/documentation/services-web-api). They are a work of the U.S. government, in the public domain: the NWS calls them "open data, free to use for any purpose."
