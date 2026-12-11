# Основные разметки T2T-CHM13 v2.0 (hs1)

BED — 0-based half-open, GTF — 1-based inclusive. Таблица содержит прямые ссылки или источники для производных треков.

| Трек | Источник и назначение |
|---|---|
| hs1.ncbiRefSeq.gtf.gz | [UCSC RefSeq](https://hgdownload.soe.ucsc.edu/goldenPath/hs1/bigZips/genes/hs1.ncbiRefSeq.gtf.gz). Транскрипты, экзоны, CDS и UTR. |
| hs1.refseq.gene_loci.bed.gz | Производный BED6 из [того же RefSeq GTF](https://hgdownload.soe.ucsc.edu/goldenPath/hs1/bigZips/genes/hs1.ncbiRefSeq.gtf.gz). Объединены перекрывающиеся транскрипты с одним gene_id, хромосомой и цепью. Для сводного пересечения с генными локусами. |
| RepeatMasker | [T2T RepeatMasker](https://s3-us-west-2.amazonaws.com/human-pangenomics/T2T/CHM13/assemblies/annotation/chm13v2.0_RepeatMasker_4.1.2p1.2022Apr14.bed). Имена, классы и семейства повторов. |
| Cen/Sat | [T2T Cen/Sat v2.1](https://s3-us-west-2.amazonaws.com/human-pangenomics/T2T/CHM13/assemblies/annotation/chm13v2.0_censat_v2.1.bed). Центромерные и сателлитные массивы. |
| Сегментные дупликации | [T2T Segmental Duplications](https://s3-us-west-2.amazonaws.com/human-pangenomics/T2T/CHM13/assemblies/annotation/chm13v2.0_SD.bed). Дополнительный флаг для участков с похожими копиями. |
| Теломеры | [T2T Telomere](https://s3-us-west-2.amazonaws.com/human-pangenomics/T2T/CHM13/assemblies/annotation/chm13v2.0_telomere.bed). Контекст теломерных участков. |
| lalli.hs1.recombination_autosomes_1mb.bed.gz | Производный BED из [карты Lalli et al. в координатах T2T](https://github.com/JosephLalli/phasing_T2T/tree/main/resources/recombination_maps/t2t_native_scaled_maps). Интенсивность рекомбинации в cM/Mb в четвёртой колонке. |
| hs1.chrom.sizes.txt | [UCSC, размеры хромосом hs1](https://hgdownload.soe.ucsc.edu/goldenPath/hs1/bigZips/hs1.chrom.sizes.txt). Для валидации координат. |

Карта охватывает 22 аутосомы. Для окон до 1 Мб накопленная генетическая позиция интерполирована на границах. Ставка — разность cM, делённая на ширину окна в Мб. Крайние окна ограничены опубликованными маркерами. Вне покрытия используйте NA.
