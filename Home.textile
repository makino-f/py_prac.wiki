// import sys
// import re
// import os
// import datetime

// g_log_file = None

// def main(folder, files):
// 	global g_log_file
// 	fname = datetime.datetime.now().strftime('%Y%m%d_%H%M%S') + '.txt'
// 	g_log_file = open(fname, 'w')
	
// 	for file in files:
// 		with open(folder + '\\' + file, encoding='utf-8') as f:
// 			for line in f:
// 				print_var_data1(line.rstrip('\n'), 'Machine A', 'state', ['正常','異常','不明'])
// 				print_var_data3(line.rstrip('\n'), 'Machine A', 'flag1', ['正常','異常','不明'], 'flag2', None, 'flag3', None)
	
// 	g_log_file.close()
// 	if input('save log? [y/n] : ') != 'y':
// 		os.remove(fname)

// def log_print(out):
// 	global g_log_file
// 	g_log_file.write(out + '\n')
// 	print(out)

// def print_var_data1(line, label, var, conv = None):
// 	var_data, conv = get_var_data(line, label, var, conv)
// 	if var_data != '':
// 		log_print('{:<48}'.format(line[:48]) + var_data + ('(' + conv + ')' if conv != '' else ''))

// def print_var_data3(line, label, var1, conv1, var2, conv2, var_3, conv3):
// 	var_data1, conv1 = get_var_data(line, label, var1, conv1)
// 	var_data2, conv2 = get_var_data(line, label, var2, conv2)
// 	var_data3, conv3 = get_var_data(line, label, var_3, conv3)
// 	if var_data1 != '':
// 		out = '{:<48}'.format(line[:48]) + var_data1 + ('(' + conv1 + ')' if conv1 != '' else '')
// 		if var_data2 != '':
// 			out += '\n' + ' ' * 48 + var_data2 + ('(' + conv2 + ')' if conv2 != '' else '')
// 			if var_data3 != '':
// 				out += '\n' + ' ' * 48 + var_data3 + ('(' + conv3 + ')' if conv3 != '' else '')
// 		log_print(out)

// def get_var_data(line, label, var, conv) -> tuple[str, str]:
// 	if label in line:
// 		equal = re.search(var + r' *= *\d+', line)
// 		colon = re.search(var + r' *: *\d+', line)
// 		if equal:
// 			var_data = equal.group()
// 		elif colon:
// 			var_data = colon.group()
// 		else:
// 			var_data = ''

// 		if var_data:
// 			data = re.search(r'\d+', var_data)
// 			if conv:
// 				try:
// 					conv = conv[int(data.group())]
// 				except IndexError:
// 					conv = 'Unknown'
// 				return var_data, conv
// 			else:
// 				return var_data, ''
// 	return '', ''

// if __name__ == '__main__':
// 	// バッチファイル(@echo off  python xxx.py %1  pause)にフォルダをドラッグドロップする
// 	folder = sys.argv[1]
// 	files = ['profile1.txt', 'profile2.txt', 'profile3.txt']
// 	if os.path.isdir(folder):
// 		main(folder, files)

