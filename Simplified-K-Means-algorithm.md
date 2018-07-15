1.	Choose first K points as a cluster centers.
2.	Group points around the given cluster centers - for each point define a center that is most close to the point.
3.	Recalculate the cluster centers (average of all points in the cluster)
4.	Check the termination condition – no points move to other clusters or maximum iteration LIMIT was made.
5.	Repeat from 2 till the termination condition fulfills.
6.	Evaluate the Quality of the clusters found. The Quality is equal to an average of diameters of the cluster divided by distance to other clusters. For example, in case of k = 3 the quality is equal 
q = (d1/D12 + d1/D13 + d2/D21 + d2/D23 + d3/D31 + d3/D32) / 6, 
where di is a diameter of cluster i and Dij is a distance between centers of cluster i and cluster j.
