# Дополнительная разметка после liftOver

Файл encode.ccre_v4.lifted_hg38_to_hs1.bed.gz содержит проекцию [ENCODE cCRE v4 на GRCh38](https://users.moore-lab.org/ENCODE-cCREs/Supplementary-Data/Supplementary-Data-1.GRCh38-cCREs-V4.bed.gz) в координаты hs1 по [UCSC chain hg38→hs1](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/liftOver/hg38ToHs1.over.chain.gz). Использован -minMatch=0.95 без -multiple. BED3+3 содержит два исходных ID ENCODE и класс.

Перенесено 2 341 922 из 2 348 854 исходных строк. У 4 174 интервалов часть удалена из проекции, 1 863 отмечены как удалённые и 895 — как разделённые. Трек годится для дополнительного регуляторного контекста. Учитывайте неполноту проекции в уникальных для T2T районах.
