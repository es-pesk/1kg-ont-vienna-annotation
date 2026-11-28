# Разметки GRCh38/hg38

В BED координаты 0-based half-open, в GTF — 1-based inclusive. Перед пересечением сверить имена и состав контигов. Полные файлы сжаты gzip.

| Файл | Источник | Применение |
|---|---|---|
| gencode.v50.primary_assembly.annotation.gtf.gz | [GENCODE Human v50, GRCh38.p14](https://www.gencodegenes.org/human/release_50.html) · [GTF](https://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_50/gencode.v50.primary_assembly.annotation.gtf.gz) | Гены, транскрипты, CDS, UTR, экзоны и расстояния до TSS. |
| Supplementary-Data-1.GRCh38-cCREs-V4.bed.gz | [ENCODE cCRE v4, Supplementary Data 1](https://users.moore-lab.org/ENCODE-cCREs/Supplementary-Data/Supplementary-Data-1.GRCh38-cCREs-V4.bed.gz) · [SCREEN](https://screen.wenglab.org/) | Кандидатные промоторы, энхансеры и другие регуляторные элементы. |
| ucsc.hg38.repeatmasker.bed.gz | [UCSC / RepeatMasker](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/rmsk.txt.gz) | Имя, класс, семейство и ориентация повторов. |
| ucsc.hg38.tandem_repeats.bed.gz | [UCSC / Simple Repeats](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/simpleRepeat.txt.gz) | Тандемные повторы и их консенсусные мотивы. |
| ucsc.hg38.segmental_duplications.bed.gz | [UCSC / Segmental Duplications](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/genomicSuperDups.txt.gz) | Дополнительный флаг для областей с похожими копиями, где локус или разрыв могут интерпретироваться неоднозначно. |
| ucsc.hg38.gaps.bed.gz | [UCSC / Gap](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/gap.txt.gz) | Пробелы сборки в интервалах и около разрывов. |
| ucsc.hg38.phastcons100way_elements.bed.gz | [UCSC / phastConsElements100way](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/database/phastConsElements100way.txt.gz) | Эволюционно консервативные элементы. |
| decode.grch38.recombination_1mb.bed.gz | [deCODE, Pálsson et al.](https://doi.org/10.1038/s41586-024-08450-5) · [Zenodo, v1.0.0](https://zenodo.org/records/14025565) | Материнские и отцовские оценки кроссоверов и некроссоверов на аутосомной сетке с шагом 1 Мб. Региональный фон для интервала кандидата и точек разрыва. |

Популяционный VCF берётся из [официальной коллекции 1KG ONT Vienna](https://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/1KG_ONT_VIENNA/). Записывайте версию использованного VCF и состав выборки.

## Карта рекомбинаций

Колонки 1–3 — BED, 4–7 — материнские CO и отцовские CO (cM/Mb), материнские NCO и отцовские NCO (NCO/Mb на потомка). Карты объединены по хромосоме и центру окна. Интервал BED равен [центр − 500 000, центр + 500 000) с ограничением по длине хромосомы.

Оценки получены на исландских семейных данных. NCO рассчитаны по перекрывающимся окнам 3 Мб на сетке с шагом 1 Мб. Трек характеризует региональный фон. Участки вне опубликованной сетки, включая некоторые концы аутосом, получают NA.
