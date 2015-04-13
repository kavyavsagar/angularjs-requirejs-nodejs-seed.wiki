**The time difference has been calculated in 24 hours : TimeDiff('0900', '1700');**

function TimeDiff(start, end){

        var ahr = start.substr(0, 2),
	amin = start.substr(2);

	var bhr = end.substr(0, 2),
	bmin = end.substr(2);

	//today
 	var d = new Date();
	var da = d.getDate();
    	var m = d.getMonth() + 1;
	var y = d.getFullYear();
	 
	var timeStart = new Date(y, m, da,  ahr, amin);
	var timeEnd = new Date(y, m, da,  bhr, bmin);
	 
	var diff = timeEnd - timeStart;

	diff = msToTime(diff);

	return diff;      
}
function msToTime(duration) {
    var  minutes = parseInt((duration/(1000*60))%60)
        ,hours = parseInt((duration/(1000*60*60))%24);

    hours = (hours < 10) ? "0" + hours : hours;
    minutes = (minutes < 10) ? "0" + minutes : minutes;

    return hours + "." + minutes;
}

**Convert time in am and pm then calculated its difference : TimeDiff('02:00 AM', '05:30 PM');**

function TimeDiff(start, end)
{
    var sparts = start.split(/ |:/);

	var hrs = Number(sparts[0]);
	var mnts = Number(sparts[1]);
	var format = sparts[2];

	if (format == "PM" && hrs < 12) hrs = hrs + 12;
	if (format == "AM" && hrs == 12) hrs = hrs - 12;
	var hours =hrs.toString();
	var minutes = mnts.toString();
	if (hrs < 10) hours = "0" + hours;
	if (mnts < 10) minutes = "0" + minutes;

	var date1 = new Date();
	date1.setHours(hours );
	date1.setMinutes(minutes);	

	var eparts = end.split(/ |:/);;
	var hrs = Number(eparts[0]);
	var mnts = Number(eparts[1]);
	var format = eparts[2];
	if (format == "PM" && hrs < 12) hrs = hrs + 12;
	if (format == "AM" && hrs == 12) hrs = hrs - 12;
	var hours = hrs.toString();
	var minutes = mnts.toString();
	if (hrs < 10) hours = "0" + hours;
	if (mnts < 10) minutes = "0" + minutes;
	//alert(hours+ ":" + minutes);
	var date2 = new Date();
	date2.setHours(hours );
	date2.setMinutes(minutes);
	

var diff = date2.getTime() - date1.getTime();

var hours = Math.floor(diff / (1000 * 60 * 60));
diff -= hours * (1000 * 60 * 60);

var mins = Math.floor(diff / (1000 * 60));
diff -= mins * (1000 * 60);

return  hours + " hours : " + mins + " minutes " ;

}
