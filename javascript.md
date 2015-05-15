## int convert to format datetime	
    var convertIntToString=function(val,format){
		var date=new Date(parseInt(val)*1000);
		var obj={
			yyyy : date.getFullYear(),
			yy : date.getFullYear().toString().substr(2),
			mm : date.getMonth().length ==2 ? date.getMonth() : '0' + date.getMonth().toString(),
			dd : date.getDay().length ==2 ? date.getDay() : '0' + date.getDay().toString(),
			h : date.getHours(),
			i : date.getMinutes(),
			s : date.getSeconds(),
			ms : date.getMilliseconds()
		};
                var str = '';
		if(format = "yyyy/mm/dd H:i")
		    str = obj['yyyy'] + '/' + obj['mm'] + '/' + obj['dd'] + ' ' + obj['h'] + ':' + obj['s'];
		return str;
	}`
## Input text validation number
    $('#counter__c').keypress(function(e) {
            var verified = (e.which == 8 || e.which == undefined || e.which == 0) ? null : String.fromCharCode(e.which).match(/[^0-9]/);
            if (verified) {e.preventDefault();}
    });
## Ajax Sand-core
     Note: class: "cl_ajax" o vi tri dau tien
     < a href="/site/foo" class="cl_ajax btn btn-primary" _cl_get_metadata="hide_me_show_next" >Simple< /a>
    file: callback.js
     CL.funcs['vote_err'] = function(a, params, data)
    {
    	vote();
    };
     CL.funcs['vote_success'] = function(a, params, data)
    {
    	vote();
    };
    if (typeof CL.metadata.vote_success == 'undefined')
        CL.metadata.pending_member =
            {
                method : 'POST', 
                callbacks : {
                    'success' : [
                        {
                            func : 'vote_success'
                        }
                    ],
                    'err' : [
                                 {
                                     func : 'vote_err'
                                 }
                             ],
                }
        };


