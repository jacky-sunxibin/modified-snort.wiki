Welcome to the modified-snort wiki!
As we known, most of the rule keywords in Snort are based on packet-level traffics, and the most of features in KDDCup'99 data set are based on connection/session-level records, therefore, most of features in KDDCup'99 data set can't be used by Snort. this project mainly mapped the features in KDDCup'99 data set into the rule keywords of Snort by modifying its source code. At present, the modified Snort can support the features(1-9) of basic connection, the features(23-31) based on 2 seconds time window and the features(32-41) based on previous 100 connections window. the mapping relations between the features and rule keywords are shown as the following table.

<table border="1" style="text-align: center;">
			<caption>Table 1.Map Features into Snort Rule Keywords</caption>
			<thead>
				<th>Features in KDDCup'99</th>
				<th>Rule Keywords in Snort</th>
		     </thead>
			
			<tr>
				 <td>duration</td>
				 <td>duration</td>
			</tr>
			<tr>
				 <td>protocol type</td>
				 <td>protocol</td>
			</tr>
			<tr>
				 <td>service</td>
				 <td>dst port</td>
			</tr>
			<tr>
				 <td>flag</td>
				 <td>sessionFlags</td>
			</tr>
			<tr>
				 <td>land</td>
				 <td>sameip</td>
			</tr>
			<tr>
				 <td>wrong_fragment</td>
				 <td>overlapfragment</td>
			</tr>
			<tr>
				 <td>urgent</td>
				 <td>urgentCount</td>
			</tr>
			<tr>
				 <td>count</td>
				 <td>twoSecondsSameDstHostSessions</td>
			</tr>
			<tr>
				 <td>srv_count</td>
				 <td>twoSecondsSameDstServiceSessions</td>
			</tr>
			<tr>
				 <td>serror_rate</td>
				 <td>twoSecondsSameDstHostSynErrorRate</td>
			</tr>
			<tr>
				 <td>srv_serror_rate</td>
				 <td>twoSecondsSameDstServiceSynErrorRate</td>
			</tr>
			<tr>
				 <td>rerror_rate</td>
				 <td>twoSecondsSameDstHostRejErrorRate</td>
			</tr>
			<tr>
				 <td>srv_rerror_rate </td>
				 <td>twoSecondsSameDstServiceRejErrorRate</td>
			</tr>
			<tr>
				 <td>same_srv_rate</td>
				 <td>twoSecondsSameDstHostServiceRate</td>
			</tr>
			<tr>
				 <td>diff_srv_rate</td>
				 <td>twoSecondsSameDstHostDiffServiceRate</td>
			</tr>
			<tr>
				 <td>srv_diff_host_rate</td>
				 <td>twoSecondsSameDstServiceDiffDstHostRate</td>
			</tr>
			<tr>
				 <td>dst_host_count</td>
				 <td>before100SameDstHostSessions</td>
			</tr>
			<tr>
				 <td>dst_host_srv_count</td>
				 <td>before100SameDstHostServiceSessions</td>
			</tr>
			<tr>
				 <td>dst_host_same_srv_rate</td>
				 <td>before100SameDstHostServiceRate</td>
			</tr>
			<tr>
				 <td>dst_host_diff_srv_rate	</td>
				 <td>before100SameDstHostDiffServiceRate</td>
			</tr>
			<tr>
				 <td>dst_host_same_src_port_rate</td>
				 <td>before100SameDstHostSourcePortRate</td>
			</tr>
			<tr>
				 <td>dst_host_srv_diff_host_rate</td>
				 <td>before100SameDstHostServiceDiffSIPRate</td>
			</tr>
			<tr>
				 <td>dst_host_serror_rate</td>
				 <td>before100SameDstHostSynErrorRate</td>
			</tr>
			<tr>
				 <td>dst_host_srv_serror_rate</td>
				 <td>before100SameDstHostServiceSynErrorRate</td>
			</tr>
			<tr>
				 <td>dst_host_rerror_rate</td>
				 <td>before100SameDstHostRejErrorRate</td>
			</tr>
			<tr>
				 <td>dst_host_srv_rerror_rate</td>
				 <td>before100SameDstHostServiceRejErrorRate</td>
			</tr>
		</table>


