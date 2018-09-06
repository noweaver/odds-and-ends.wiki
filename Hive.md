# Hive

## Hive 데이터, 로컬 CSV 파일로

* Comma
    ```bash
    $ hive -e 'select * from some_table' | sed 's/[\t]/,/g' > /home/yourfile.csv
    ```

* Tab
    ```bash
    $ hive -e 'select * from some_table' > /home/yourfile.tsv
    ```
