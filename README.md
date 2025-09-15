# bai3
bai3

using System;
using System.Collections.Generic;
using System.Windows.Forms;

namespace WindowsFormsApp3
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void label3_Click(object sender, EventArgs e)
        {

        }

        private void radioButton1_CheckedChanged(object sender, EventArgs e)
        {

        }

        private void radioButton2_CheckedChanged(object sender, EventArgs e)
        {

        }

        private void Form1_Load(object sender, EventArgs e)
        {

        }

        private void label5_Click(object sender, EventArgs e)
        {

        }

        private void label2_Click(object sender, EventArgs e)
        {

        }

        private void label1_Click(object sender, EventArgs e)
        {

        }

        private void label4_Click(object sender, EventArgs e)
        {

        }

        private void textBox1_TextChanged(object sender, EventArgs e)
        {

        }

        private void textBox2_TextChanged(object sender, EventArgs e)
        {

        }

        private void dateTimePicker1_ValueChanged(object sender, EventArgs e)
        {

        }

        private void checkBox1_CheckedChanged(object sender, EventArgs e)
        {

        }

        private void checkBox2_CheckedChanged(object sender, EventArgs e)
        {

        }

        private void checkBox3_CheckedChanged(object sender, EventArgs e)
        {

        }

        private void button1_Click(object sender, EventArgs e)
        {
            //lấy họ tên
            string hoten = textBox1.Text;
            //lấy ngày sinh
            string ngaysinh = dateTimePicker1.Value.ToShortDateString();
            //lấy giới tính 
            string gioitinh = "";
            if (radioButton1.Checked)
                gioitinh = radioButton1.Text;
            else if (radioButton2.Checked)
                gioitinh = radioButton2.Text;
            //lấy sở thích
            List<string> sothich = new List<string>();
            if (checkBox1.Checked) sothich.Add(checkBox1.Text);
            if (checkBox2.Checked) sothich.Add(checkBox2.Text);
            if (checkBox3.Checked) sothich.Add(checkBox3.Text);
            //ghép thông tin 
            MessageBox.Show("Họ tên: " + hoten + "\nNgày sinh: " + ngaysinh + "\nGiới tính: " + gioitinh + "\nSở thích: " + string.Join(", ", sothich));
        }
    }
}
