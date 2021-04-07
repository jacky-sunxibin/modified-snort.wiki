Welcome to the modified-snort wiki!
As we known, most of the rule keywords in Snort are based on packet-level traffics, and the most of features in KDDCup'99 data set are based on connection/session-level records, therefore, most of features in KDDCup'99 data set can't be used by Snort. this project mainly mapped the features in KDDCup'99 data set into the rule keywords of Snort by modifying its source code. At present, the modified Snort can support the features(1-9) of basic connection, the features(23-31) based on 2 seconds time window and the features(32-41) based on previous 100 connections window. the mapping relations between the features and rule keywords are shown as the following table.

| Features in KDDCup'99       | Rule Keywords in Snort                  |
|-----------------------------|-----------------------------------------|
| duration                    | duration                                |
| protocol type               | protocol                                |
| service                     | dst port                                |
| flag                        | sessionFlags                            |
| land                        | sameip                                  |
| wrong_fragment              | overlapfragment                         |
| urgent                      | urgentCount                             |
| count                       | twoSecondsSameDstHostSessions           |
| srv_count                   | twoSecondsSameDstServiceSessions        |
| serror_rate                 | twoSecondsSameDstHostSynErrorRate       |
| srv_serror_rate             | twoSecondsSameDstServiceSynErrorRate    |
| rerror_rate                 | twoSecondsSameDstHostRejErrorRate       |
| srv_rerror_rate             | twoSecondsSameDstServiceRejErrorRate    |
| same_srv_rate               | twoSecondsSameDstHostServiceRate        |
| diff_srv_rate               | twoSecondsSameDstHostDiffServiceRate    |
| srv_diff_host_rate          | twoSecondsSameDstServiceDiffDstHostRate |
| dst_host_count              | before100SameDstHostSessions            |
| dst_host_srv_count          | before100SameDstHostServiceSessions     |
| dst_host_same_srv_rate      | before100SameDstHostServiceRate         |
| dst_host_diff_srv_rate      | before100SameDstHostDiffServiceRate     |
| dst_host_same_src_port_rate | before100SameDstHostSourcePortRate      |
| dst_host_srv_diff_host_rate | before100SameDstHostServiceDiffSIPRate  |
| dst_host_serror_rate        | before100SameDstHostSynErrorRate        |
| dst_host_srv_serror_rate    | before100SameDstHostServiceSynErrorRate |
| dst_host_rerror_rate        | before100SameDstHostRejErrorRate        |
| dst_host_srv_rerror_rate    | before100SameDstHostServiceRejErrorRate |